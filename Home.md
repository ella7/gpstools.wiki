# Work Plan
Intent for a given working session. Intended to be very short term items. 
* Work through parsing all of the edge cases in a FIT file
  * see last work entry and pick up where left off
* After much poking around, it appears that if an expanded component has the same name/def_num as an existing field for the data message, the value of the expanded component should be added to the existing field rather than adding a new field. 
* get rid of value (done) and "number of empty feilds" tracking for FITCSVParser
* Handle the "extra commas" issue for good - I believe the commas are a result of the following:
  * I think the FitCSVTool treats definition rows as though they have a number of fields equal to the largest number of fields for any record (data or definition) of that type in the file. If we can get and store that number for each record type, we can write the right number of extra commas to match what FitCSVTool does. 


* Future:
  * Create an AbstractFactory class and GPSTrackFactory and FITFileFactory that each inherit from this AbstractFactory
    * The factory would have the following functions:
       * buildFromPath() - takes the path, figures out the file type, checks to see if a valid version exists in cache and inits from .csv or .fit
       * buildFromCSV() - gets the CSVParser service and makes the call to get the GPSTrack or FIT\File
       * buildFromFIT() -                                  "
  * Should I split out the Code that creates GPSTracks from the code that works in more native FIT speak?
  * Split out the FitCSVTool controls from the FITCSVParser
  * Add tests for the existing functionality


# Work Log
Journal of sorts of the completed work. Typically a cut and paste with any additional detail from the Work Plan. Good place to capture any terminal commands that might not be remembered easily down the road.

### 11 Nov 2021
* Added handling for multi-value fields. The implementation right now feels a bit kludgey, but seems to be functional.
* Updated FIT\DataMessage::getValidFields() to work with fields that don't a def_num
* After much poking around, it appears that if an expanded component has the same name/def_num as an existing field for the data message, the value of the expanded component should be added to the existing field rather than adding a new field.

### 06 Nov 2021
* Added component expansion


### 05 Nov 2021
* Fixed [issue #4](https://github.com/ella7/gpstools/issues/4) (floats with no fractional components were losing their ".0")
* Moved scale and offset application into single function in FITParser. 
* Added getValidFields to DataMessage so the FITCSVWriter can just write valid fields and ignore invalid.

### 04 Nov 2021
* FITCSVWriter now uses the Symfony Filesystem:dumpFile() method to write the CSV file. 
* Moved a test output to the cache_dir
* Handle subfields in FITParser - seems to be working, but was done quickly
* Started to handle the scale factor. Ran into an issue where my tool writes a value of 23 but the java tool is writing 23.0. Not sure how to know when to include the decimal, particularly considering that this value has a base type of uint32. 


### 03 Nov 2021
* Removed the idea of "raw_value" from Fields and FieldDefinitions for now. The property still exists on ReferenceFields, but has a different meaning. It may come back for Fields in DataMessages, but doesn't make sense for FieldDefinitions now that we understand how to calculate the size of the field from the number of values, or the number of values from the size of the field. 

### 02 Nov 2021
* Added ability to retrieve a field definition by message and field names rather than number as they're stored in MESSAGE_TYPES
* Updated FITCSVParser so that it gets a complete DefinitionMessage when parsing the CSV file (rather than sparse version it was creating).
* Got rid of original GlobalProfile class. Renamed GlobalProfile2 to GlobalProfile, but the whole class should only be accessed by the GlobalProfileAccess class except for testing.
* added setType and setBaseType to FieldDefinition and FieldType so that passing a base type or field type array to this function will result in the creation of FieldType and BaseType objects. 
* Need to abstract this and make it part of AutoSettablePropertiesTrait - see TODO list at the bottom of this doc.

### 01 Nov 2021
* Created FIT\BaseType class, added `size` to GlobalProfile::BASE_TYPES constant, and added access functions to GlobalProfileAccess
* Temporary changes to handle new understanding of the potential for multiple values per field. Still need fix how FITCSVParser builds definition message objects so that the FITCSVWriter can work regardless of how the messages were created (from CSV or .fit).

### 31 Oct 2021
* Started working through parsing all of the edge cases in a FIT file
  * Created a FIT\File class and made ParseFile return a FIT\File
  * Updated FITCSVWriter to write a FIT\File to CSV
  * Created debug functionality that allows you to specify how many messages to read in.
  * Created an application test that reads in n rows of a FIT file and writes those to a CSV file. 
    * and then compares that CSV file with n rows of the expected CSV file - this fails currently for several reasons

### 29 Oct 2021
* updated FITParserTest to test the reading of Definition records
* installed monolog and added it to the FITParser - need to learn a little better.
* made significant progress on the FITParser::readFieldData

### 28 Oct 2021
* Some cleanup on GenerateProfile including making it its own command
* Added extract-elevation command
* Significant changes to FITParser primarily around readDefinitionMessage - should be ready to start reading data records now

### 21 Oct 2021
* Removed references to GlobalProfile from FITCSVParser
* Added basic testing for GPSTrackFactory

### 21 Oct 2021
* Moved the code responsible for executing the FITCSVTool into its own class (out of FITCSVParser). Added symfony/process to handle the execution (instead of exec()) and started basics tests.
* Figured out how to access parameters from a unit test, but decided against using that for now. 
```php
self::bootKernel();
$container = static::getContainer();
$param = $container->get('parameter_bag')->get('app.some_param');
```

### 20 Oct 2021
* Merge the AutoSettableProperties work into the dev branch
* Spent a fair amount of time debugging Definition::addField(). The problem is I've changed and been inconsistent about the following:
  * the index of the array has been the `$field->def_num` the `$field->name` and has also been unindexed. I need to make some clear decisions here. For now I'm going with unindexed and will evaluate how that impacts other parts of the code.
* Rename the existing FITParser to FITCSVParser
* Added some basic testing of FITCSVParser and fixed a lot of small things that broke along the way. All tests passing again. 

### 19 Oct 2021
I got very lazy about updating this work log. Significant progress has been made on two fronts: 
* I finished code that successfully parsed and wrote back the Activity.csv file that's included with the FIT SDK (see commits on Oct 8th). 
* I've have the major blocks of a parser which can read the binary FIT file without going through the intermediate CSV layer. These are on a dev branch. For the near future, I'll be working on the dev branch as I'm making bigger messier changes.
* Also created the "AutoSettableProperties" Trait and changed the downstream classes to use this rather than repeating that code so frequently. I had tried to do this previously but gave up when it didn't easily work. On the second attempt I realized I was just making some very basic namespacing mistakes. 

### 7 Oct 2021
**VERY IMPORTANT UPDATE**

Major change of plans today. It's clear to me now that once the FitCSV tool has parsed the original fit file and created the CSV file, there's no use in trying to connect every data field with a field definition. More than that, it's not really possible. I'm going to get rid of functionality that attempted to get field definitions for data fields. This work is of course captured if I ever want to go back. The last commit prior to this change is [here](https://github.com/ella7/gpstools/commit/a7ac7a9785641d7d7959b302eb3142cb04bb7af7). 

Completed today:
* Make DataMessages::fields an array of Field objects which will have name, value, and units. This means units will take up memory that isn't really needed (timestamps are always measured in seconds for example), but as we're dealing with reading and writing messages, I think this makes the most sense.
* Change the reader, writer, and the Message classes to handle the above change
* Add a test which reads in a CSV Fit file, parses it, writes it back out in CSV format, and compares the two files
  * Small new bug where empty field objects are not created and thus not written back out - otherwise working.

### 6 Oct 2021
This is less about what was done, and more about what I was trying to do:
* Write an array of message objects back to a CSV file
  * For a given data message field, get the appropriate field definition
  * The `FieldDefinition` may contain `SubfieldDefinitions` and/or `ComponentDefinitions` whose properties should supersede those from the FieldDefinition. I will call the Definition that should actually be used, the "final" FieldDefinition.
  * We need the ability to get this final FieldDefinition for any given field:
    * Starting with the DefinitionMessage. DefinitionMessage::getFinalFieldDefinition
      * Is there a FieldDefinition for the given field_index?
        * If so, does that FieldDefinition have Subfields we need to consider - ask the FieldDefinition for it's finalFieldDefinition
        * If not, the field is a component or there's an error in the file
          * We now need to ask each FieldDefinition for its finalFieldDefinition and then ask each finalFieldDefinition if it has a component matching the name we're seeking
          * The problem is: some component fields expand into multiple fields of the same name. I don't know how common this is in practice, but it exists in the global profile. This means that for those cases, it is not possible to get the proper component definition from the data row. The bigger problem is that if a data row contains multiple fields with the same name, the structure of the message object won't work since the fields property (array) is indexed by the name of the field. This would result in only the last field with a given name in the message being stored (previous fields would be overwritten. Because this will be a significant refactoring, for now I am going to hack the global profile to get rid of duplicate components names and create an [issue](https://github.com/ella7/gpstools/issues/3).  

### 5 Oct 2021
* More on the handling of subfields:
  * Because the name of a subfield and the name of the field will not match (when a subfield is being used), the idea of looking for a field definition based on the field_name provided in the data_message row does not make sense. 
  * For example, Field 3 in a file_id message might be defined as a `product` field. The subsequent data row has `garmin_product` in Field 3, which is a subfield of `product`. 
  * This leads me to believe that the index of the field in a fields array is critical as it is the only key between the subfield in the data row and the field definition in the definition row. 
  * From today's commit message: When a field definition contains subfields, the message must be passed so that subfield reference fields can be evaluated against the message. These changes allow that to work. Would be more correct to get the dynamically created field definition and then ask it for units - future work.


### 28 Sep 2021
**SUBFIELDS**
* It turns out an understanding of subfields will be required. A field definition can state that the field has one or more subfields. Each subfield must have one or more reference fields which are effectively a set of rules to determine whether the main field definition should be used, or if a subfield definition should be used (from the [docs](https://developer.garmin.com/fit/protocol/) "Care must be taken to define reference field/value combinations that are unambiguous for each desired subfield"). This is a way to make dynamic fields. The first example I came across: 
  * The `file_id` definition message specifies a product field. 
  * The `file_id` data message, however, does not have a product field. This is because the `file_id:product` field has a subfield `garmin_product` that should be used if the field `manufacturer` has a raw_value of 1, 13, or 15. All of this needs to be handled in order to leverage the correct field definition.
 
**Field Definition Number or Field Number**
* It does not look like I need to worry about field number for now. It appears this is all handled converting from .fit to .csv and vice-versa.

### 26 Sep 2021
* I've had a hard time deciding where to put the functionality that takes a row of csv and turns it into a `FIT\Message`
  * For now I'll split the difference: the `Fit\Message` class will get an initFromArray function, but the `FITParser` will convert the csv array just enough to match the required array structure. I think it's a reasonable compromise until I have a stronger reason to do one or the other. 
* Now have working version of the following (likely with cleanup required):
  * Create generic FITMessage class 
  * Read all rows from a CSV FIT file (a CSV representation of the FIT file as produced by FitCSVTool.jar) into memory in the form of an array of message objects (only definition message objects for now)

### 22 Sep 2021
* Created beginnings of `FIT\Message` classes
* Added function to FITParser that gets all `FIT\Messages` from a FIT CSV file. Not completed. 

### 22 Sep 2021
* Use FitCSVTool to translate from FIT to CSV, back to FIT, and then again to CSV and compare the results:
  * If you use the -u flag to remove all unknown fields when first going from .fit -> .csv, you can subsequently go from .csv -> .fit -> .csv -> .fit without introducing any change. More accurately, this was the case for the one file for which I tested this use case. It's possible this is not always true. 
  * Created a testing account in Strava so I have a place to upload created .fit files for some level of external validation. 


### 20 Sep 2021
* Set GPSTrack properties dynamically from a map of properties to FIT session data (see commit from this date for more info)

### 18 Sep 2021
* create a command to read a .fit file and output a GPX version of the activity
  * added Twig to the project with `composer require template` command
  * moved old Twig templates into this new project
  * created a Fit2GPX command that takes a FIT file as input and creates a GPX file in the same directory - this would overwrite any files that already exist. Lots of room for additional options (like overwrite or not, allow specification of output file path, type of GPX, etc.)

### 12 Sep 2021
* using `config/services.yaml` to set configuration parameters and inject them into constructors for `App\Service\FITParser`
* added the latest FitCSVTool jar to the app's bin directory - not 100% settled on best place to keep this, but seems reasonable for now
* ported GPSTrack, GPSTrackPoint, GPSCoord, and GPSLap to the project
* ported enough of GPSTrackFactory to get a working version up and running - see [last of today's commits](https://github.com/ella7/gpstools/commit/95afe730ca75e3473a30a8c031d3a9b941def92b) 

### 11 Sep 2021
* create new ella7/console-command to work with Symfony 5
* update TestCommand to use the new InteractiveOptionCommand
* update README for ella7/console-command to show basic install and usage

### 10 Sep 2021
* Create a tag to archive the older version in case it's needed for another project, but continue development on dev (the dev branch of `ella7/console-command` seems to be the one where most up-to-date code resides 
* The old `ella7/console-command` on Master branch uses "ContainerAwareCommand" which is now deprecated

* [create hello world command](https://github.com/ella7/gpstools/commit/aee3ceba419bd0c87df6d26e1f3f544ed65d2989)
* refresh memory on console command in Symfony 5
* find most up-to-date versions of the key models and factories and add them to the project
  * the only copy I could find was in ~/Sites/gpstools.ella7.com

### 08 Sep 2021
**Starting over. It's been too long, and there's not much in src anyway. I'm going to delete all files from the repo and start over.**
* Delete all files from repo
* Create new Symfony project
* Commit new files

### 04 Sep 2021
It's obviously been a while. So long that I'm currently unsure of where the most recent tools are for manipulating GPS files. I believe the most recent work is associated with editing files for the treadmill, but I'm unsure. At this point, I almost feel like I need to start over - again. I'm using Symfony 5 in other projects, and at a minimum, would like to update to the same here. This project is still using ella7/console-command. I don't remember for sure, but I think the need for that is obviated in Symfony 5, or at least I don't think it's backward compatible. 

The next step needs to be one of planning and organization. Not sure there's a working copy of anything anywhere right now. Not good. 

### 30 Nov 2019
* Create new branch of ella7/console-command for development 
* Compose ella7/console-command into this project
* Modify console-command
  * add interaction-level flag which takes three modes: none, missing_only, all
  * add functionality that respects that flag and ask user for values for options accordingly

### 29 Nov 2019
* Create new github repo and empty symfony project
* Will work on master branch until there's a stable version and will then branch and version master
* Get a hello world Command working
```
$ symfony new gpstools
$ cd gpstools
$ git remote add origin https://github.com/ella7/gpstools.git
$ git branch --set-upstream-to=origin/master master
$ git push --force
```

# ToDo and Questions
Longer term list of things that need to be addressed
* Look at this list and get rid of things that are done :-) 
* Better understand the "action_level" in monolog. Specifically, I'd like for Monolog to respect the verbosity of phpunit. If I call phpunit with verbosity=debug, I'd like a higher level of logging.
* Figure out how to use Traits or something similar so that setPropertiesFromArray functionality can be added to many of the classes I'm using.
* `\FIT\GlobalProfile::FIELD_TYPES` contain a list of values as an array where the key is the number and value is the member value (i.e.: 4 => 'activity'). This is perfect when given the number and the member value is needed, but inefficient when the member value is given and the number is needed (i.e.: I'm given 'activity' and I need to lookup the number 4). I think I will start referring to these as the raw_value and value as I believe this is what `python-fitparse` does and it seems to make sense. The question is this: should both value and raw_value always be stored or should only one be used and the other looked up as needed. If you only had to go from raw_value to value, lookups would be easy. Having to go the other way makes this more troublesome. For now, I'm going to add raw_value to the fields so that writing back to a FIT file doesn't require reverse translation.  
* Learn about GitHub's built in project management features. I believe most of this file would be better placed within the "Projects" tab. A wiki will do for now.
* There has to be a way to access the actual InputOption object after it's been created - if so, I should be able to automate more of setOptionInteractively(). 
* Learn how to better use atom-autocomplete-php
* Update AutoSettablePropertiesTrait such that properties that have an object type whose setter is passed an array, will first look to see if the object has the AutoSettablePropertiesTrait - if it does, it will create an object from the passed array and then set the property.
    * Need to abstract this and make it part of AutoSettablePropertiesTrait
  * You could ask the AutoSettableProperties class if the properties array is valid
  * By default, the validator would look to see if any of the properties keys match any of the auto-settable properties
  * You could also have a propertiesRequiredForAutoConstruction() and propertiesRequiredForAutoSetting() or something like that. Implementing classes could return a list of required properties for these two scenarios, but by default they return an empty list. 
  * should probably have a default constructor for AutoSettableProperties
* Field.type can be a FieldType or a BaseType. Perhaps they can use the same interface? See notes in BaseTypeInterface.php