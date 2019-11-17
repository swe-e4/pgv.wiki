The following is the sequence of the seeder calls and additional information about them.

### 1. RoleSeeder
* Create lecturer and adviser role.

### 2. UserSeeder
* Call the user factory 50 times.

### 3. MilestoneSeeder
* Create delivery of the specification book and delivery of the project milestone.

### 4. GroupSeeder
* Call the group factory 125 times.
* 60 percent of groups reach milestone one (125 * 0,6 = 75)
* 60 percent of groups with milestone one reach milestone two (75 * 0,6 = 45)

### 5. StudentSeeder
* Call the student factory 1.000 times.

### 6. AppointmentsSeeder
* Call the appointment factory 2.000 times.