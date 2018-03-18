This page will briefly go through the beans unique to Batch by describing there fields and potentially what still needs to be properly consolidated.

##Batch

#Integer batchId;
- The batchId field is the unique key used for storing batch objects within a database 

#String resourceId;
- Currently the resourceId is unknown as to its use and what it is an ID for (3/18/2018)

	private String trainingName;
	private String name;
	private Trainer trainer;
	private Trainer coTrainer;
	//TODO consolidate skillType and skills
	private SkillType skillType;                                             
	private List<Integer> skills;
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