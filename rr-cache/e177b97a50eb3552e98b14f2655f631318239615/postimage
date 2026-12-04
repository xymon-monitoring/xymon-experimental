#!/bin/sh
#----------------------------------------------------------------------------#
# Xymon client bootup script.                                                #
#                                                                            #
# This invokes xymonlaunch, which in turn runs the Xymon client and any      #
# extensions configured.                                                     #
#                                                                            #
# Copyright (C) 2005-2011 Henrik Storner <henrik@hswn.dk>                    #
# "status" section (C) Scott Smith 2006                                      #
#                                                                            #
# This program is released under the GNU General Public License (GPL),       #
# version 2. See the file "COPYING" for details.                             #
#                                                                            #
#----------------------------------------------------------------------------#
#
# $Id$

# Default settings for this client
MACHINEDOTS="`uname -n`"			# This systems hostname
SERVEROSTYPE="`uname -s | tr '[ABCDEFGHIJKLMNOPQRSTUVWXYZ/]' '[abcdefghijklmnopqrstuvwxyz_]'`"	# This systems operating system in lowercase
XYMONOSSCRIPT="xymonclient-$SERVEROSTYPE.sh"

# Command-line mods for the defaults
while test "$1" != ""
do
	case "$1" in
	  --hostname=*)
	  	MACHINEDOTS="`echo $1 | sed -e 's/--hostname=//'`"
		;;
	  --os=*)
	  	SERVEROSTYPE="`echo $1 | sed -e 's/--os=//' | tr '[ABCDEFGHIJKLMNOPQRSTUVWXYZ/]' '[abcdefghijklmnopqrstuvwxyz_]'`"
		;;
	  --class=*)
	        CONFIGCLASS="`echo $1 | sed -e 's/--class=//' | tr '[ABCDEFGHIJKLMNOPQRSTUVWXYZ/]' '[abcdefghijklmnopqrstuvwxyz_]'`"
		;;
	  --help)
	  	echo "Usage: $0 [--hostname=CLIENTNAME] [--os=rhel3|linux22] [--class=CLASSNAME] start|stop"
		exit 0
		;;
	  start)
	  	CMD=$1
		;;
	  stop)
	  	CMD=$1
		;;
	  restart)
	  	CMD=$1
		;;
	  status)
	  	CMD=$1
		;;
	esac

	shift
done

XYMONCLIENTHOME="`dirname $0`"
if test `echo "$XYMONCLIENTHOME" | grep "^\."`
then
	# no full path, so add current directory to XYMONCLIENTHOME
	# This may give you "XYMONCLIENTHOME=/usr/local/xymon/./client" - if you 
	# run this script from /usr/local/xymon with "./client/runclient.sh" - 
	# but it works fine.
	XYMONCLIENTHOME="`pwd`/$XYMONCLIENTHOME"
fi

export MACHINEDOTS SERVEROSTYPE XYMONOSSCRIPT XYMONCLIENTHOME CONFIGCLASS

MACHINE="`echo $MACHINEDOTS | sed -e 's/\./,/g'`"
export MACHINE

# The log and tmp directories are the ones xymonclient.cfg names. xymoncmd
# reads the file as xymonlaunch will and expands the '$NAME' it is given
# against it, so a value naming another variable, as XYMONTMP="$XYMONHOME/tmp"
# does, comes out as the client programs see it. A file naming no tmp
# directory gets XYMONTMP's built-in default, as those programs do. Where the
# file names no log directory, or xymoncmd cannot run, the directory under
# XYMONCLIENTHOME is used.
CLIENTLOGS="`$XYMONCLIENTHOME/bin/xymoncmd --env=$XYMONCLIENTHOME/etc/xymonclient.cfg printf '%s' '$XYMONCLIENTLOGS' 2>/dev/null`"
test "$CLIENTLOGS" != "" || CLIENTLOGS="$XYMONCLIENTHOME/logs"
CLIENTTMP="`$XYMONCLIENTHOME/bin/xymoncmd --env=$XYMONCLIENTHOME/etc/xymonclient.cfg printf '%s' '$XYMONTMP' 2>/dev/null`"
test "$CLIENTTMP" != "" || CLIENTTMP="$XYMONCLIENTHOME/tmp"

# launcher_running PID -- true while xymonlaunch PID still executes. kill -0
# alone answers for a zombie too, and in a container whose PID 1 never reaps,
# an xymonlaunch that has exited stays one for good: it counts as gone. Its
# state is read from ps, as stat on Linux and the BSDs and as s on Solaris;
# where ps gives neither, kill -0 decides.
launcher_running()
{
	kill -0 $1 2>/dev/null || return 1
	st=`ps -o stat= -p $1 2>/dev/null || ps -o s= -p $1 2>/dev/null`
	case "$st" in
		*Z*) return 1 ;;
	esac
	return 0
}

case "$CMD" in
  "start")
	if test ! -w $CLIENTLOGS; then
		echo "Cannot write to the $CLIENTLOGS directory"
		exit 1
	fi
	if test ! -w $CLIENTTMP; then
		echo "Cannot write to the $CLIENTTMP directory"
		exit 1
	fi

	if test -s $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid; then
		echo "Xymon client already running, re-starting it"
		oldpid=`cat $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid`
		$0 --hostname="$MACHINEDOTS" stop || { echo "Not starting the Xymon client beside the one still stopping"; exit 1; }
		# stop waited for xymonlaunch to exit: a pidfile naming another
		# running launcher now is from a start run meanwhile, which this
		# one must neither remove nor start beside.
		newpid=`cat $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid 2>/dev/null`
		if test -n "$newpid" && test "$newpid" != "$oldpid" && launcher_running $newpid; then
			echo "Xymon client was started meanwhile (xymonlaunch PID $newpid)"
			exit 0
		fi
		rm -f $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid
	fi

	# --env, as the server's xymon.sh does: the launcher expands each task's
	# pidfile path itself, so it must read what its tasks read - all of which
	# already load this file through ENVFILE.
	$XYMONCLIENTHOME/bin/xymonlaunch --config=$XYMONCLIENTHOME/etc/clientlaunch.cfg --env=$XYMONCLIENTHOME/etc/xymonclient.cfg --log=$CLIENTLOGS/clientlaunch.log --pidfile=$CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid
	if test $? -eq 0; then
		echo "Xymon client for $SERVEROSTYPE started on $MACHINEDOTS"
	else
		echo "Xymon client startup failed"
	fi
	;;

  "stop")
	if test -s $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid; then
		pid=`cat $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid`
		kill $pid
		# xymonlaunch waits up to 30 seconds for its tasks to exit: wait
		# for it in turn, so that a restart does not start the next one
		# beside them.
		n=0
		while launcher_running $pid && test $n -lt 35
		do
			sleep 1
			n=`expr $n + 1`
		done
		if launcher_running $pid; then
			echo "Xymon client is still stopping after 35 seconds (xymonlaunch PID $pid)"
			exit 1
		else
			echo "Xymon client stopped"
		fi
	else
		echo "Xymon client not running"
	fi
	;;

  "restart")
	if test -s $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid; then
		$0 --hostname="$MACHINEDOTS" stop || { echo "Not starting the Xymon client beside the one still stopping"; exit 1; }
	else
		echo "Xymon client not running, continuing to start it"
	fi

	$0 --hostname="$MACHINEDOTS" --os="$SERVEROSTYPE" start
	;;

  "status")
	if test -s $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid
	then
		kill -0 `cat $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid`
		if test $? -eq 0
		then
			echo "Xymon client (clientlaunch) running with PID `cat $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid`"
			exit 0
		else
			echo "Xymon client not running, removing stale PID file"
			rm -f $CLIENTLOGS/clientlaunch.$MACHINEDOTS.pid
			exit 1
		fi
	else
		echo "Xymon client (clientlaunch) does not appear to be running"
		exit 3
	fi
	;;

  *)
	echo "Usage: $0 start|stop|restart|status" >&2
	exit 2

esac

exit 0

