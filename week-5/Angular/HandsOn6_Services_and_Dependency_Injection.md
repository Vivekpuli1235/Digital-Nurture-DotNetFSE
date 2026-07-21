# Hands-On 6: Services & Dependency Injection

**Goal:** Create Angular services (`CourseService`, `EnrollmentService`), manage shared state between components, and demonstrate service-to-service injection and component-level providers.

**Steps:**
1. Create `Course` interface model.
2. Generate `CourseService` (`services/course.service.ts`) with root scope (`providedIn: 'root'`).
3. Generate `EnrollmentService` (`services/enrollment.service.ts`) with root scope.
4. Inject `CourseService` into `EnrollmentService`, `CourseListComponent`, and `HomeComponent`.
5. Demonstrate component-level providers with `NotificationService` inside `NotificationComponent`.

```bash
ng generate service services/course
ng generate service services/enrollment
ng generate service services/notification
ng generate component components/notification
```

```typescript
export interface Course {
  id: number;
  name: string;
  code: string;
  credits: number;
  gradeStatus: 'passed' | 'failed' | 'pending';
}
```

```typescript
import { Injectable } from '@angular/core';
import { Course } from '../models/course.model';

@Injectable({
  providedIn: 'root'
})
export class CourseService {
  private courses: Course[] = [
    { id: 101, name: 'Angular Fundamentals', code: 'CS101', credits: 3, gradeStatus: 'passed' },
    { id: 102, name: 'ASP.NET Core Web API', code: 'CS102', credits: 4, gradeStatus: 'pending' },
    { id: 103, name: 'Entity Framework Core', code: 'CS103', credits: 3, gradeStatus: 'passed' },
    { id: 104, name: 'Microservices Architecture', code: 'CS104', credits: 4, gradeStatus: 'pending' },
    { id: 105, name: 'RxJS & NgRx State Management', code: 'CS105', credits: 3, gradeStatus: 'pending' }
  ];

  getCourses(): Course[] {
    return this.courses;
  }

  getCourseById(id: number): Course | undefined {
    return this.courses.find(c => c.id === id);
  }

  addCourse(course: Course): void {
    this.courses.push(course);
  }
}
```

```typescript
import { Injectable } from '@angular/core';
import { CourseService } from './course.service';
import { Course } from '../models/course.model';

@Injectable({
  providedIn: 'root'
})
export class EnrollmentService {
  private enrolledCourseIds: number[] = [];

  constructor(private courseService: CourseService) {}

  enroll(courseId: number): void {
    if (!this.enrolledCourseIds.includes(courseId)) {
      this.enrolledCourseIds.push(courseId);
    }
  }

  unenroll(courseId: number): void {
    this.enrolledCourseIds = this.enrolledCourseIds.filter(id => id !== courseId);
  }

  isEnrolled(courseId: number): boolean {
    return this.enrolledCourseIds.includes(courseId);
  }

  getEnrolledCourses(): Course[] {
    return this.courseService.getCourses().filter(c => this.enrolledCourseIds.includes(c.id));
  }
}
```

```typescript
import { Injectable } from '@angular/core';

@Injectable()
export class NotificationService {
  private messages: string[] = [];

  addMessage(msg: string): void {
    this.messages.push(msg);
  }

  getMessages(): string[] {
    return this.messages;
  }
}
```

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { NotificationService } from '../../services/notification.service';

@Component({
  selector: 'app-notification',
  standalone: true,
  imports: [CommonModule],
  providers: [NotificationService],
  template: `
    <div class="notification-box">
      <h3>Scoped Component Notifications</h3>
      <ul>
        <li *ngFor="let m of messages">{{ m }}</li>
      </ul>
    </div>
  `
})
export class NotificationComponent {
  messages: string[];

  constructor(private notificationService: NotificationService) {
    this.notificationService.addMessage('Instance created for NotificationComponent');
    this.messages = this.notificationService.getMessages();
  }
}
```
