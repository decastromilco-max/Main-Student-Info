public class Student {
    private String lastName;
    private String firstName;
    private String middleName;
    private String course;
    private String email;
    private int age;
    private int studentNumber;
    private int yearLevel;
    private int birthYear;
    private double gpa;

    private Student(Builder builder) {
        this.lastName = builder.lastName;
        this.firstName = builder.firstName;
        this.middleName = builder.middleName;
        this.age = builder.age;
        this.studentNumber = builder.studentNumber;
        this.course = builder.course;
        this.yearLevel = builder.yearLevel;
        this.email = builder.email;
        this.gpa = builder.gpa;
        this.birthYear = builder.birthYear;
    }

    // Getters for Master List display
    public String getLastName() { return lastName; }
    public String getFirstName() { return firstName; }
    public String getMiddleName() { return middleName; }
    public int getAge() { return age; }
    public int getStudentNumber() { return studentNumber; }
    public String getCourse() { return course; }
    public int getYearLevel() { return yearLevel; }
    public String getEmail() { return email; }
    public double getGpa() { return gpa; }
    public int getBirthYear() { return birthYear; }

    public static class Builder {
        private String lastName;
        private String firstName;
        private String middleName;
        private String course;
        private String email;
        private int age;
        private int studentNumber;
        private int yearLevel;
        private int birthYear;
        private double gpa;

        public Builder setLastName(String ln) { this.lastName = ln; return this; }
        public Builder setFirstName(String fn) { this.firstName = fn; return this; }
        public Builder setMiddleName(String mn) { this.middleName = mn; return this; }
        public Builder setAge(int age) { this.age = age; return this; }
        public Builder setStudentNumber(int sn) { this.studentNumber = sn; return this; }
        public Builder setCourse(String c) { this.course = c; return this; }
        public Builder setYearLevel(int yl) { this.yearLevel = yl; return this; }
        public Builder setEmail(String e) { this.email = e; return this; }
        public Builder setGpa(double gpa) { this.gpa = gpa; return this; }
        public Builder setBirthYear(int by) { this.birthYear = by; return this; }

        public Student build() { return new Student(this); }
    }
}