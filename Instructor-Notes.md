# Instructor Notes

## Step 1

### Understanding this step

The point of this step is to get familiar with the existing codebase. It is not to learn about TDD practices.

1. The codebase is NOT production ready code, there are some small but significant compromises (architectural violations) used to help focus this exercise.
2. The codebase uses a ports-and-adapters approach to separate the API layer from the Application Layer. There is no Domain Layer for this exercise.
3. The codebase the ServiceStack web framework, and its patterns.
   1. HTTP requests are first processed by Validators and then passed to the Service Operation method (such as seen in `BookingsService`).
   2. Service operations are method calls in a service class that must be named according to the HTTP verb. They have a single parameter, called the Request DTO, and they return the Response DTO. Those request and response DTOs are defined in the `Apis/ServiceOperations` folder.  
   3. Request Validators (such as `CreateBookingRequestValidator`) are automatically executed by the framework when an inbound request arrives. There is no wiring required by the developer. If the request is invalid in any way, then the request is terminated, and the respective service operation is not executed.
   4. Throwing exceptions is supported as a way to end execution. If thrown, they are handled centrally and mapped to HTTP status codes in the `ServiceHost.cs` by the `MapExceptionToStatusCode` property.  
4. The main focus on this exercise is the class `AvailabilitiesApplication.cs` where the student will be writing their code. There are hints at what to do there.
5. The student should read the README.md file for context.
6. There are pre-built handy extension methods in the `Other` folder which are there to be used.
7. There are integration tests that can be run to test this first phase. 

### Performing this step

1. Students should study the context given in the `README.md` file and write the code in the `AvailabilitiesAplication.cs` class for the two methods that implement the remaining application.
2. They are constrained to finishing this exercise in 60-90mins.
3. Students are not required to complete the exercise in full but spend the time attempting it. Once completed, they are not required to keep their code. 
4. They are advised to write this code in whatever way they write code today and not try to do it in any kind of TDD way.
5. They should do this as a group, ideally in the same room.
6. They should draw sketches/pictures to help them resolve the algorithm presented by timeslots in a timeline, and they should draw the possible scenarios. Doing all that in their heads is too much cognitive load for them. 
7. The instructor could choose to walk them through drawing the various availability timelines on a whiteboard, as the students will likely reference them later (even though they are also documented in the `README.md`).
8. The instructor is on hand to clarify any questions.
9. The students should use the existing integration tests to verify their work when done.

## Step 2

The purpose of this step is to start learning TDD practices given all the same conditions (except the time constraint)

### Prerequisites

1. Students either stash, or branch to save their existing code, or they roll-back or revert their code. They need to reset the repository back to the way it was before Step 1.
2. The instructor can choose to revise the previous exercise by reflecting on the cognitive difficulty of dealing with availabilities versus dealing with unavailabilities.
3. The instructor needs to revise the basic idea that this layer (Application Layer) is a coordination layer. Its primary responsibility is to read state, and then update state (using the `IStorage<Availability>` service). The change of state is defined by the parameters of each function in this class. 
   1. The job of the programmer, therefore, is simply to load the state from the state store, perform the logical operation on that state, given the command parameters, then save the state back to the state store, and return a result.
   2. The programmer needs to apply SOLID, KISS,  DRY and YAGNI principles to achieve that
   3. Given they just did this exercise and probably didn't consider those factors the first time around, they need something to guide them to do that this time around.  

### Taking the first step - No availabilities

1.  Students gather around a single machine to mob the first few steps
2. The instructor reaffirms the separation of concerns pattern.
   1. Read the state
   2. Operate on state
   3. Save the changed state
   4. Return a result
3. The instructor asks the students to create a unit test class, ready to solve this problem
4. The instructor asks the students to write the first unit test, asking them "what would you do if the read state returned no availabilities?"
   1. Do they agree that this is a test case?
   2. Do they agree that if this was really the case in the real world then the system is in an invalid date?
   3. Do they agree on what should be done? (i.e. throw `ArgumentException` as stated in `README.md`)
   4. Do they know how to mock the `IStorage<Availability>` to simulate no records?
5. The students write the first test, which should request the state from storage, and should throw an exception that should return an appropriate 400 exception (i.e. `ArgumentException` or `ResourceNotFoundException`).
6. Students now write the code to pass this first unit test (The integration tests will still fail)

### Next Step - No availability

1. Write the next test
   1. which would be reserving a timeslot where there is availability. 
   2. Make sure students round up the requested time slot using this function: 
```c#
var availableSlot = new TimeSlot(slot.Start.ToNextOrCurrentQuarterHour(), slot.Duration);
```
2. This test should test that an exception is thrown (`ResourceConflictException`) with some appropriate message, as mentioned in the `README.md`.

### Next Step - Overlaps 

1. The next test considers the next scenarios where the requested time slot overlaps an existing gap in availabilities. There are 3 test cases:
   1. The StartDate of the timeslot overlaps an existing availability (but ends in a gap)
   2. The StartDate of the timeslot appears in a gap, but the duration has it overlap the next availability.
   3. The StartDate of the timeslot appears in a gap, but the duration has skip over any other availabilities.

2. Students will need to start refactoring their code (for readability) and come up with a testing scheme for managing test timeslots, so that their tests are highly readable.
3. At this point, the developers may break out to their own machines and the central machine projects their code on a screen for copying by others.

### Other tests

* Fully overlapping
* Fully underlapping
* Precisely overlapping (Matching both start and end)
* Precisely overlapping the start of an availability but ends halfway through
* Slot starts at the start of the availability and end halfway through the availability
* Slot starts halfway through availability and precisely ends at the end of the availability

* Then next function.

