# Upgrade notes for Amqphp, all version.


## Version 0.9.2 - November 2011.

 * Renamed  the  event  loop  helper objects  from  'SelectHelper'  to
   'ExitStrategy'.      Made    analogous    renames     on    consts,
   i.e. \amqphp\SELECT_COND -> \amqphp\STRAT_COND

 * **Changed the behaviour  of a Connection during a  select loop - by
   default,  no  exit strategy  is  used!!   Note  that this  is  very
   different to the  old behaviour in which, by  default, a STRAT_COND
   (SELECT_COND) strategy  is set.** If  you are upgrading  from older
   versions  of Amqphp,  add  the following  code  to make  Connection
   behaviour                    backward                   compatible:
   `$connection->pushExitStrategy(\amqphp\STRAT_COND);`

 * Changed  the  Connection  exit strategy  (previously  SelectHelper)
   implementation to allow use of multiple strategies.

 * Altered  channel  creation  behaviour  in  \amqphp\Connection,  the
   single  getChannel method is  replaced by  openChannel, getChannel.
   Backward compat  code is in place  so that if  getChannel is called
   without any argument (i.e. as per previous behaviour), a warning of
   type  E_USER_DEPRECATED is  emitted  and the  call  is diverted  to
   openChannel

 * Added  an optional  "Factory"  class to  assist  with creating  and
   configuring  connections.   Using  this  component  means  you  can
   externalise  connection  configuration  (connection parameters  and
   broker  setup)  in to  XML  files,  the  factory will  both  create
   connections   and   run   sequences   of  commands   (i.e.   broker
   configuration).  Use is optional but recommended.

 * Added   a  new   API   component  to   handle   Channel  events   -
   \amqphp\ChannelEventHandler - this replaces the closures set in the
   Channel->setXXXCallback methods

 * Simplified  and slightly relaxed  the \amqphp\wire\Method  class, a
   new  public field  Method->amqpClass  is used  to  replace lots  of
   getter calls to getClassProto, getMethodProto

 * Tightened up  the behaviour of  Channels that receive  messages for
   un-available consumers (i.e. high prefetch count, etc.) - these are
   now rejected

 * Added  new consumer  getter  / setter  methods,  added support  for
   "manually starting a consume session on a broker" so that you're no
   longer forced  to enter an event  loop in order to  start a consume
   session on a broker.

 * Added Channel->toggleFlow() method

 * Made \amqphp\wire\Method objects serializable.

 * Removed the  API distinction between amqp class  and method fields,
   these are  now all accessed through the  same getter/setter methods
   (getField/setField)

 * Tweaked behaviour  of \amqphp\wire\Method wire  serialise method to
   work  round issues  in  current RabbitMQ  version  (until at  least
   2.6.1) where protocol invalid  fields are returned from the broker.
   This means  that if  you specify field  values that break  the amqp
   protocol rules, the method will still build, and may trigger errors
   on the broker.

 * Implemented  Channel and  Consumer persistence  in  the pconnection
   namespace

 * Added an APC persistence helper implementation



## Version 0.9.1, July 2011

This was a pre-release version containing an initial implementation of
persistent connections, do not use this version.

## Version 0.9, May 2011.

### New features / Changes

1.  Changed  the root  namespace  from  `amqp_091`  to `amqphp`.   The
auto-load-able  branch  uses  this  namespace already.   A  couple  of
reasons for this change; firstly  the underscore in the root namespace
could  confuse some  older PHP5.2  based class  loaders which  use the
underscore as  a package delimiter, secondly  this is a  better name -
the root namespace now identifies the library in use (amqp_091 was too
generic).

2. Removed the event  loop functionality from the `\amqphp\Connection`
class in  placed this in  a separate class,  `\amqphp\EventLoop`.  The
reason  for   this  is  that  Amqphp  now   supports  multiple  broker
connections  - you can  create connections  to 2  or more  brokers and
consume   from    both   at   the   same   time.     Note   that   the
`Connection->select()`  method is  still  in place,  it  uses the  new
implementation too.

3. Moved the SELECT_* consts out of the `\amqphp\Connection` class and
made them stand-alone consts.  This  was done because these consts are
now used by more than one implementation class.

4. Changed  the timeout based  EventLoop exist strategies so  that the
second parameter passed to `Connection->setSelectMode()` is an integer
(microseconds)  rather  than a  fraction.   This  is  to simplify  the
timeout  calculations,  and  to   be  more  consistent  with  the  php
`socket_select()` and `stream_select()` functions.

### Suggestions on how to upgrade

Here are some suggestions on how to handle the above changes in your code.

1. This  is pretty much a search  and replace job.  In  most cases you
should be able  to change the namespace alias at the  top of your code
files from `amqp_091` to `amqphp`.  For info, [here's the commit where
I                               made                              this
change](https://github.com/BraveSirRobin/amqphp/commit/f1367d813aad184c9b51693fe9442fdaf6c295db).
If this change causes you issues  and you're using Linux you might try
using sed to do the replace for you, something along the lines of this
may help: `sed -i  's/amqp_091/amqphp/' 'find . -name '*.php''` [NOTE:
that sed command should have backticks around `find . -name '*.php'` -
I can't do this here because it clashes with the Github Wiki syntax!]

2. These  changes *should*  be backwards compatible  - let me  know if
this one causes you problems.   This is the most important new feature
in the 0.9 release, you now have the ability to consume from more than
one Amqp broker  at the same time, using  an "asynchronous" processing
model.

3. This change should also  be backwards compatible as the class-level
consts are still in place.  I expect to remove these for version 1.0

4. This one changes the way that you specify timeouts for event loops,
here's an equivalent before and after sample:

Before

`$conn->setSelectMode(amqp\SELECT_TIMEOUT_REL, 1, 0.5);`

After

`$conn->setSelectMode(amqp\SELECT_TIMEOUT_REL, 1, 500000);`

The third parameter is a microseconds figure (1 millionth of a second).