This page will briefly go through the beans unique to Batch by describing there fields and potentially what still needs to be properly consolidated.

### Batch
This is the batch object that is returned by HTTP calls and contains objects instead of references from other services

_Integer batchId;_
- The batchId field is the unique key used for storing batch objects within a database 

_String resourceId;_
- Currently the resourceId is unknown as to its use and what it is an ID for (3/18/2018)

_String trainingName;_ (Caliber)
_String name;_ (Minerva)
- The "trainingName" and "name" fields are two fields that were not properly consolidated from Minerva and Caliber Batch Services. Currently both inherit there value from conversion of the SimpleBatch's training_name field. It is not 
verified that these two fields are treated the same by Janus atm and should be more further confirmed before merging. 

Trainer trainer;
- A trainer object that represents the primary trainer for this batch

Trainer coTrainer;
- A trainer object that represents an optional co-trainer for this batch

_SkillType skillType_(Caliber);                                             
_List<Integer> skills_(Minerva);
- The "skillType" and "skills" fields both represent skills that the batch are related are associated with. These two fields should be consolidated if possible and properly updated on Janus.

	private TrainingType trainingType;
	//TODO consolidate location and batchLocation
	private String location;
	private BatchLocation batchLocation;
	private Address address;
	private Short goodGradeThreshold;
	private Short borderlineGradeThreshold;
	private Set<Trainee> trainees;
	private Integer weeks;
	private Integer gradedWeeks;
	private Date startDate;
	private Date endDate;
	private Integer curriculum;
	private Integer focus; 
	private BatchStatusLookup batchStatus;
	private Set<Note> notes;