Design Spec
============

General Design Guidelines
---------------------------

### Code Guidelines / Documentation

#### Naming
I've been following these general rules:

* public functions:  lower case start, camel case for words: `def djangoBackup()`
* private functions: two underscores, then same as public: `def __somePrivateFunc()`
* classes: Camelcase, starting with uppercase:  `class SomeClassILove():`

#### Comments / documentation

Using doxygen, we kinda have to do it like this -- with the exception of the docstrings -- I think that's just better than comments:

##### Files

        """@package docstring
        Our main Backup Class

        This module will do most backup related tasks.
        """

Right at the top of the file.

##### Classes
Classes are documented right below the definition.  The first line is the brief, the rest is the detail.

        class Backup():
	    """
            Will read it's configuration from *somewhere*.

	    Will create a FileList based on entries in the configuration.

	    Has routines to create a backup at the destination (from the
	    configuration)
	    """

##### Functions
Functions are identical to classes, but they have parameters and returns.  I also document member variables used as parameters and/or returns.

	def getFiles(self):
		""" 
		Return an array of the files found matching our parameters 

		Uses class variables passed into the instance:
		@param[in] self.directories      List of directories to search.
		@param[in] self.exclude_regexps  List of regular expressions to exclude.
		@param[out] self.files
		@returns self.files List of files found.
		"""

##### And Variables
Variables must be documented OVER the variable being doc'ed.  Inline comments will NOT work for doxygen.

		## List of directories to search for backup files.
		self.directories = directories

		## List of compiled regular expressions to exclude 
		#  from the files found
		self.exclude_regexps = self.__preCompile(exclude_regexps)
		
		## Will contain a list of files found, after directories are 
		#  searched, and excludes processed.
		self.files = None

###Class Layout / design
#### dJango - Under Construction

#### packages/modules/classes

The utility classes will be organized like this:

        src
        └──dbackup
            ├──Backup.py - High level classes -- interface to webapi
            ├──FileList.py - Classes / functions dealing with producing a list of files.
            ├──Destination.py - Classes / Functions dealing with writing out the backup

* Right now, unit tests are text to the class files (test_Backup.py), but they need to be moved to a test directory.
* I don't like the name of the modules.  Destination sounds like it should be backup.  Maybe Backup.py should be frontend?
* Don't know where django stuff should live -- maybe source/dJango/site?  source/site?




## Phase 1 dBackup Specs
Moved to another page -- [[Design Spec - Phase 1]]

## Phase 2 dBackup Specs
* Handle backups from multiple machines from one front end.
* Scheduling
* Detailed backup / restore reporting



## kBackup Specs
* Archive format and compression method as well as other parameters get detected automatically during restore or verify operation. You do not need to know how you created the archive, KBACKUP will find it out for you.
* You can use gzip(1) or compress(1) to compress your archives.
* If you have some sensitive data, you can use pgp(1) (Pretty Good Privacy) to compress and encrypt your archives using public key encryption. (Ever wanted to send a tape or disk of sensitive data to someone else? Now you can!) 3.2
* You can schedule backup or restore operations to be executed at a later time or even regularly. KBACKUP supports full at(1) functionality.
* KBACKUP can use double buffering to keep your tape drive streaming continuously even on slow or heavily loaded machines. No longer corrupt your tapes by starting and stopping the drive every few seconds.
* You can keep lists of files and directories that you want to exclude from backups. You can also include and/or exclude files by using standard shell patterns.
* You have the choice between full or incremental backups.
* You can keep different configuration files for your backup tasks. Sample configurations files for backups to tape or floppy disk are included. No manual configuration file editing, just go through the menus and change whatever you like.
* support for accessing remote devices for easy support of LAN backups.
* Tape Drive Support
	* When using tapes or mountable block devices (see section 8.2.3), a complete directory of all files in the archive gets stored at the beginning of the archive. You no longer need to read all the long archive to find out what files it contains.
	* Each archive on a tape is preceded by a header containing option settings, parameters, compress*ion format, date, backup type, etc. This maintains compatibility across different versions of this software and, as it is stored in readable format, helps you restore the data manually if you cannot use KBACKUP for what reason ever 3.1.
	* KBACKUP supports tapes, floppy-drives and removable media like removable hard-drives, magneto-optical drives or others.
	* Reliably handle multi-volume archives. There is no limit for your archives' sizes. By using the MULTIBUF program, KBACKUP automatically detects the length of your tapes.
	* The same MULTIBUF program is capable of performing any operation on the end of a tape, like e.g. telling an automatic loading mechanism to change tapes.