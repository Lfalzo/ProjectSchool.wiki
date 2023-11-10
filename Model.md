**book**

    @Id
    private String codiCycle;
    @NotEmpty(message = "{NotEmpty.cycle.namecycle}")
    private String nameCycle;
    @Min(value = 1)
    private int qttUFs;
    @Min(value = 20)
    private int hours;
 
[cycle java class](https://github.com/Lfalzo/ProjectSchool/blob/bdcd2286e7637f68520ed232c4f010281a918838/src/main/java/com/example/ProjectSchool/model/Cycle.java)

