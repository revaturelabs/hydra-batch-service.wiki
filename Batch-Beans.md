This page will briefly go through the beans unique to Batch by describing there fields and potentially what still needs to be properly consolidated.

### Batch
This is the batch object that is returned by HTTP calls and contains objects instead of references from other services

_Integer batchId_
- The batchId field is the unique key used for storing batch objects within a database 

_String resourceId_
- Currently the resourceId is unknown as to its use and what it is an ID for (3/18/2018)

_String trainingName_ (Caliber)
_String name_ (Minerva)
- The "trainingName" and "name" fields are two fields that were not properly consolidated from Minerva and Caliber Batch Services. Currently both inherit there value from conversion of the SimpleBatch's training_name field. It is not 
verified that these two fields are treated the same by Janus atm and should be more further confirmed before merging. 

_Trainer trainer_
- A trainer object that represents the primary trainer for this batch

_Trainer coTrainer_
- A trainer object that represents an optional co-trainer for this batch

_SkillType skillType_(Caliber)                                             
_List<Integer> skills_(Minerva)
- The "skillType" and "skills" fields both represent skills that the batch are related are associated with. SkillType is an enum that has its origin the Skill service. These two fields should be consolidated if possible and properly consolidated with Skill service if possible.

_TrainingType trainingType_
- An enum type that represents what type of training the batch is receiving such as Revature, University, etc. Origin is in Skill service. 

_String location_ (Caliber)
_private BatchLocation batchLocation_ (Assignforce)
- These fields are used to hold the location information about a batch. The location field is a string while BatchLocation is seperate object holding the location information split into more fields. These two fields need further consolidating.

_private Address address_
- Address Object holding information about the batch's address. Address shares much of the same information as location and should also be consolidated with location and BatchLocation if possible

_Short goodGradeThreshold_
_Short borderlineGradeThreshold_

	private Set<Trainee> trainees;
	private Integer weeks;
	private Integer gradedWeeks;
	private Date startDate;
	private Date endDate;
	private Integer curriculum;
	private Integer focus; 
	private BatchStatusLookup batchStatus;
	private Set<Note> notes;