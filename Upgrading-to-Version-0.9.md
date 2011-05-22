# Upgrade notes for Amqphp, version 0.9

Version 0.9 of Amqphp was released in beta for on May 22nd, 2010.  Some of the changes in this version are incompatible with previous versions, this document outlines these changes.

## New features / Changes

1. Changed the root namespace from `amqp_091` to `amqphp`.  The auto-load-able branch uses this namespace already.  A couple of reasons for this change; firstly the underscore in the root namespace could confuse some older PHP5.2 based class loaders which use the underscore as a package delimiter, secondly this is a better name - the root namespace now identifies the library in use (amqp_091 was too generic).
2. Removed the event loop functionality from the `\amqphp\Connection` class in placed this in a separate class, `\amqphp\EventLoop`.  The reason for this is that Amqphp now supports multiple broker connections - you can create connections to 2 or more brokers and consume from both at the same time.  Note that the `Connection->select()` method is still in place, it uses the new implementation too.
3. Moved the SELECT_* consts out of the `\amqphp\Connection` class and made them stand-alone consts.  This was done because these consts are now used by more than one implementation class.
4. Changed the timeout based EventLoop exist strategies so that the second parameter passed to `Connection->setSelectMode()` is an integer (microseconds) rather than a fraction.  This is to simplify the timeout calculations, and to be more consistent with the php `socket_select()` and `stream_select()` functions.

## Suggestions on how to upgrade

Here are some suggestions on how to handle the above changes in your code.

1. This is pretty much a search and replace job.  In most cases you should be able to change the namespace alias at the top of your code files from `amqp_091` to `amqphp`.  For info, here's the commit where I made this change: [[https://github.com/BraveSirRobin/amqphp/commit/f1367d813aad184c9b51693fe9442fdaf6c295db]].  If this change causes you issues and you're ion Linux you might try using sed to do the replace for you, something along the lines of this may help: `sed -i 's/amqp_091/amqphp/' 'find . -name '*.php''`