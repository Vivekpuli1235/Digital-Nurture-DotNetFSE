# Hands-On 2: Data Binding, Lifecycle Hooks & Component Communication

**Goal:** Implement interpolation, property binding, event binding, two-way binding, lifecycle hooks (`ngOnInit`, `ngOnDestroy`, `ngOnChanges`), and `@Input`/`@Output` parent-child communication.

**Steps:**
1. Implement bindings in `HomeComponent` (interpolation, `[disabled]`, `(click)`, `[(ngModel)]`).
2. Implement lifecycle hooks `ngOnInit` and `ngOnDestroy` in `HomeComponent`.
3. Create `CourseCardComponent` with `@Input() course` and `@Output() enrollRequested`.
4. Render multiple `CourseCardComponent` instances in `CourseListComponent` passing inputs and handling outputs.

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-home',
  standalone: true,
  imports: [FormsModule],
  templateUrl: './home.component.html',
  styleUrl: './home.component.css'
})
export class HomeComponent implements OnInit, OnDestroy {
  portalName: string = 'Student Course Portal';
  isPortalActive: boolean = true;
  message: string = '';
  searchTerm: string = '';

  ngOnInit(): void {
    console.log('HomeComponent initialised — courses loaded');
  }

  ngOnDestroy(): void {
    console.log('HomeComponent destroyed');
  }

  onEnrollClick(): void {
    this.message = 'Enrollment opened!';
  }
}
```

```html
<div class="home-container">
  <h1>{{ portalName }}</h1>
  <button [disabled]="!isPortalActive" (click)="onEnrollClick()">Enroll Now</button>
  <p>{{ message }}</p>

  <div class="search-box">
    <input [(ngModel)]="searchTerm" placeholder="Search courses...">
    <p>Searching for: {{ searchTerm }}</p>
  </div>
</div>
```

```typescript
import { Component, Input, Output, EventEmitter, OnChanges, SimpleChanges } from '@angular/core';

@Component({
  selector: 'app-course-card',
  standalone: true,
  templateUrl: './course-card.component.html',
  styleUrl: './course-card.component.css'
})
export class CourseCardComponent implements OnChanges {
  @Input() course!: { id: number; name: string; code: string; credits: number };
  @Output() enrollRequested = new EventEmitter<number>();

  ngOnChanges(changes: SimpleChanges): void {
    console.log('Course input changed:', changes['course'].previousValue, '=>', changes['course'].currentValue);
  }

  onEnroll(): void {
    this.enrollRequested.emit(this.course.id);
  }
}
```

```html
<div class="card">
  <h3>{{ course.name }}</h3>
  <p>Code: {{ course.code }}</p>
  <p>Credits: {{ course.credits }}</p>
  <button (click)="onEnroll()">Enroll</button>
</div>
```

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CourseCardComponent } from '../../components/course-card/course-card.component';

@Component({
  selector: 'app-course-list',
  standalone: true,
  imports: [CommonModule, CourseCardComponent],
  templateUrl: './course-list.component.html',
  styleUrl: './course-list.component.css'
})
export class CourseListComponent {
  courses = [
    { id: 101, name: 'Angular Fundamentals', code: 'CS101', credits: 3 },
    { id: 102, name: 'ASP.NET Core Web API', code: 'CS102', credits: 4 },
    { id: 103, name: 'Entity Framework Core', code: 'CS103', credits: 3 },
    { id: 104, name: 'Microservices Architecture', code: 'CS104', credits: 4 },
    { id: 105, name: 'RxJS & NgRx State Management', code: 'CS105', credits: 3 }
  ];

  selectedCourseId: number | null = null;

  onEnroll(courseId: number): void {
    console.log('Enrolling in course: ' + courseId);
    this.selectedCourseId = courseId;
  }
}
```

```html
<div class="course-list">
  <h2>Available Courses</h2>
  <div class="grid">
    <app-course-card
      *ngFor="let c of courses"
      [course]="c"
      (enrollRequested)="onEnroll($event)">
    </app-course-card>
  </div>

  <p *ngIf="selectedCourseId">Selected course ID: {{ selectedCourseId }}</p>
</div>
```
