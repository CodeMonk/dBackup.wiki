General Design Guidelines
============

Code Guidelines / Documentation
--------

### Naming
I've been following these general rules:

* public functions:  lower case start, camel case for words: `def djangoBackup()`
* private functions: two underscores, then same as public: `def __somePrivateFunc()`
* classes: Camelcase, starting with uppercase:  `class SomeClassILove():`

### Comments / documentation

Using doxygen, we kinda have to do it like this -- with the exception of the docstrings -- I think that's just better than comments:

#### Files

        """@package docstring
        Our main Backup Class

        This module will do most backup related tasks.
        """

Right at the top of the file.

#### Classes
Classes are documented right below the definition.  The first line is the brief, the rest is the detail.

        class Backup():
	    """
            Will read it's configuration from *somewhere*.

	    Will create a FileList based on entries in the configuration.

	    Has routines to create a backup at the destination (from the
	    configuration)
	    """

#### Functions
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

#### And Variables
Variables must be documented OVER the variable being doc'ed.  Inline comments will NOT work for doxygen.

		## List of directories to search for backup files.
		self.directories = directories

		## List of compiled regular expressions to exclude 
		#  from the files found
		self.exclude_regexps = self.__preCompile(exclude_regexps)
		
		## Will contain a list of files found, after directories are 
		#  searched, and excludes processed.
		self.files = None

##Class Layout / design
### dJango 
Under Construction

### packages/modules/classes

The utility classes will be organized like this:

        src
        ├──dbackup
        |   ├──Backup.py - High level classes -- interface to webapi
        |   ├──FileList.py - Classes / functions dealing with producing a list of files.
        |   ├──Destination.py - Classes / Functions dealing with writing out the backup
        └──gui
            ├──SomeFile.py -- Some gui class file

* Right now, unit tests are text to the class files (test_Backup.py), but they need to be moved to a test directory.
* I don't like the name of the modules.  Destination sounds like it should be backup.  Maybe Backup.py should be frontend?
* Don't know where django stuff should live -- maybe source/dJango/site?  source/site?

That way, the python for scripts and gui, etc looks like this:

        from dbackup.Backup import Engine
        from dbackup.Destination import something


