# Backend Fix - Rename flightbooking to enrollement

## Files to update (change package from com.example.flightbooking to com.example.enrollement):

### Main Application
- [ ] StudentEnrollmentApplication.java

### Controllers
- [ ] controller/StudentController.java
- [ ] controller/CourseController.java
- [ ] controller/EnrollmentController.java

### Services
- [ ] service/StudentService.java
- [ ] service/CourseService.java
- [ ] service/EnrollmentService.java

### Repositories
- [ ] repository/StudentRepository.java
- [ ] repository/CourseRepository.java
- [ ] repository/EnrollmentRepository.java

### Models
- [ ] model/Student.java
- [ ] model/Course.java
- [ ] model/Enrollment.java

### DTOs
- [ ] dto/ApiResponse.java
- [ ] dto/EnrollmentRequest.java

### Exceptions
- [ ] exception/GlobalExceptionHandler.java
- [ ] exception/ResourceNotFoundException.java
- [ ] exception/DuplicateResourceException.java
- [ ] exception/CapacityFullException.java
- [ ] exception/DuplicateEnrollmentException.java
