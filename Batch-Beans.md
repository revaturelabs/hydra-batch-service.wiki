This page will briefly go through the beans unique to Batch by describing there fields and potentially what still needs to be properly consolidated. Fields that should be consolidated will the fields together and which application they are originally from. The beans were originally based on Caliber's variation of the object and later merged fields from Minerva.

### Batch
This is the batch object that is returned by HTTP calls and contains objects instead of references from other services

_Integer batchId_
- The batchId field is the unique key used for storing batch objects within a database 

_String resourceId_
- Currently the resourceId is unknown as to its use and what it is an ID for (3/18/2018)

_String trainingName_ (Caliber) _String name_ (Minerva)
- The "trainingName" and "name" fields are two fields that were not properly consolidated from Minerva and Caliber Batch Services. Currently both inherit there value from conversion of the SimpleBatch's training_name field. It is not 
verified that these two fields are treated the same by Janus atm and should be more further confirmed before merging. 

_Trainer trainer_
- A trainer object that represents the primary trainer for this batch

_Trainer coTrainer_
- A trainer object that represents an optional co-trainer for this batch

_SkillType skillType_(Caliber) _List<Integer> skills_(Minerva)
- The "skillType" and "skills" fields both represent skills that the batch are related are associated with. SkillType is an enum that has its origin the Skill service. These two fields should be consolidated if possible and properly consolidated with Skill service if possible.

_Integer curriculum_
- A field inherited from Minerva's batch service. Current usage is unknown and believed to be similar to the "skillType" and "skill" fields.

_TrainingType trainingType_
- An enum type that represents what type of training the batch is receiving such as Revature, University, etc. Origin is in Skill service.

_String location_ (Caliber)
_BatchLocation batchLocation_ (Assignforce)
- These fields are used to hold the location information about a batch. The location field is a string while BatchLocation is seperate object holding the location information split into more fields. These two fields need further consolidating.

_Address address_
- Address Object holding information about the batch's address. Address shares much of the same information as location and should also be consolidated with location and BatchLocation if possible

_Short goodGradeThreshold_
- A value representing the minimum grade for a batch to be considered "green"

_Short borderlineGradeThreshold_
- A value representing the minimum grade for a batch to be considered "yellow" This value should be strictly less than goodGradeThreshold

_Set<Trainee> trainees_
- Holds a set of trainees associated with the batch

_Integer weeks_
- A value representing the total number of weeks a batch will be in training

_Integer gradedWeeks_
- A value representing the total number of weeks a batch will be graded

_Date startDate_
- The start date of the batch's training. A consolidated field from Minerva's startDate which was originally a timestamp type

_Date endDate_
- The end date of the batch's training. A consolidated field from Minerva's endDate which was originally a timestamp type

_Integer focus_
- A field inherited from Minerva's Batch. Current usage is unknown.

_BatchStatusLookup batchStatus_
- A field inherited from Minerva's Batch. The object is used to store the status of the batch

_Set<Note> notes_
- A set of note objects representing comments by trainers/QC on the entire batch.



### SimpleBatch
The SimpleBatch bean is the object directly relating to a row in the database belonging to Batch Service. It shares many of the same fields as Batch except in the case of where Batch would normally have an object, SimpleBatch simply holds an ID referencing to those objects. SimpleBatch objects are normally what is returned for calls by messages from RabbitMQ.

_Integer batchId_
- The batchId field is the unique key used for storing batch objects within a database 

_String resourceId_
- Currently the resourceId is unknown as to its use and what it is an ID for (3/18/2018)

_String trainingName_ 
- This field holds the name associated with the batch. Example is "1800 Oct16 Java" 

_Integer trainerId_
- Holds an id acting as a reference to a trainer representing the trainer of the batch

_Integer coTrainerId_
- Holds an id acting as a reference to a trainer representing the co trainer of the batch if they exist

_SkillType skillType_(Caliber) _List<Integer> skills_(Minerva)
- The "skillType" and "skills" fields both represent skills that the batch are related are associated with. SkillType is an enum that has its origin the Skill service. These two fields should be consolidated if possible and properly consolidated with Skill service if possible.

_Integer curriculum_
- A field inherited from Minerva's batch service. Current usage is unknown and believed to be similar to the "skillType" and "skill" fields.

_TrainingType trainingType_
- An enum type that represents what type of training the batch is receiving such as Revature, University, etc. Origin is in Skill service. 

_String location_ (Caliber)
_BatchLocation batchLocation_ (Assignforce)
- These fields are used to hold the location information about a batch. The location field is a string while BatchLocation is seperate object holding the location information split into more fields. These two fields need further consolidating.

_Address address_
- Address Object holding information about the batch's address. Address shares much of the same information as location and should also be consolidated with location and BatchLocation if possible

_Integer addressId_
- Holds an id acting as a reference to an address

_Short goodGradeThreshold_
- A value representing the minimum grade for a batch to be considered "green"

_Short borderlineGradeThreshold_
- A value representing the minimum grade for a batch to be considered "yellow" This value should be strictly less than goodGradeThreshold

_Integer weeks_
- A value representing the total number of weeks a batch will be in training

_Integer gradedWeeks_
- A value representing the total number of weeks a batch will be graded

_Date startDate_
- The start date of the batch's training. A consolidated field from Minerva's startDate which was originally a timestamp type

_Date endDate_
- The end date of the batch's training. A consolidated field from Minerva's endDate which was originally a timestamp type

_Integer focus_
- A field inherited from Minerva's Batch. Current usage is unknown.

_BatchStatusLookup batchStatus_
- A field inherited from Minerva's Batch. The object is used to store the status of the batch
