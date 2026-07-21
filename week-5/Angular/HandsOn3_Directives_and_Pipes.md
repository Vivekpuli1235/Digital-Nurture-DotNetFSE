# Hands-On 3: Directives & Pipes — Built-in and Custom

**Goal:** Use structural directives (`*ngIf`, `*ngFor` with `trackBy`, `*ngSwitch`), attribute directives (`[ngClass]`, `[ngStyle]`), custom attribute directive (`HighlightDirective`), and custom pipe (`CreditLabelPipe`).

**Steps:**
1. Create `HighlightDirective`: `ng generate directive directives/highlight`.
2. Create `CreditLabelPipe`: `ng generate pipe pipes/credit-label`.
3. Update `CourseCardComponent` to use `ngClass`, `ngStyle`, `*ngSwitch`, custom directive, and custom pipe.
4. Update `CourseListComponent` to use `*ngIf`, `*ngFor` with `trackBy`, and `ng-template #noCourses`.

```bash
ng generate directive directives/highlight
ng generate pipe pipes/credit-label
```

```typescript
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true
})
export class HighlightDirective {
  @Input() appHighlight: string = 'yellow';

  constructor(private el: ElementRef) {}

  @HostListener('mouseenter') onMouseEnter(): void {
    this.highlight(this.appHighlight);
  }

  @HostListener('mouseleave') onMouseLeave(): void {
    this.highlight('');
  }

  private highlight(color: string): void {
    this.el.nativeElement.style.backgroundColor = color;
  }
}
```

```typescript
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'creditLabel',
  standalone: true
})
export class CreditLabelPipe implements PipeTransform {
  transform(value: number | null | undefined): string {
    if (!value || value <= 0) {
      return 'No Credits';
    }
    return value === 1 ? '1 Credit' : `${value} Credits`;
  }
}
```

```typescript
import { Component, Input, Output, EventEmitter } from '@angular/core';
import { CommonModule } from '@angular/common';
import { HighlightDirective } from '../../directives/highlight.directive';
import { CreditLabelPipe } from '../../pipes/credit-label.pipe';

@Component({
  selector: 'app-course-card',
  standalone: true,
  imports: [CommonModule, HighlightDirective, CreditLabelPipe],
  templateUrl: './course-card.component.html',
  styleUrl: './course-card.component.css'
})
export class CourseCardComponent {
  @Input() course!: { id: number; name: string; code: string; credits: number; gradeStatus: 'passed' | 'failed' | 'pending'; isEnrolled?: boolean };
  @Output() enrollRequested = new EventEmitter<number>();
  isExpanded: boolean = false;

  get cardClasses() {
    return {
      'card--enrolled': !!this.course.isEnrolled,
      'card--full': this.course.credits >= 4,
      'expanded': this.isExpanded
    };
  }

  toggleDetails(): void {
    this.isExpanded = !this.isExpanded;
  }
}
```

```html
<div class="card" [ngClass]="cardClasses" [ngStyle]="{ 'border-left-color': course.gradeStatus === 'passed' ? 'green' : course.gradeStatus === 'failed' ? 'red' : 'gray' }" appHighlight="lightblue">
  <h3>{{ course.name }}</h3>
  <p>Code: {{ course.code }}</p>
  <p>Credits: {{ course.credits | creditLabel }}</p>

  <div [ngSwitch]="course.gradeStatus">
    <span *ngSwitchCase="'passed'" class="badge badge-success">Passed</span>
    <span *ngSwitchCase="'failed'" class="badge badge-danger">Failed</span>
    <span *ngSwitchDefault class="badge badge-secondary">Pending</span>
  </div>

  <button (click)="toggleDetails()">Show Details</button>
  <button (click)="enrollRequested.emit(course.id)">Enroll</button>
</div>
```

```typescript
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { CourseCardComponent } from '../../components/course-card/course-card.component';

@Component({
  selector: 'app-course-list',
  standalone: true,
  imports: [CommonModule, CourseCardComponent],
  templateUrl: './course-list.component.html',
  styleUrl: './course-list.component.css'
})
export class CourseListComponent implements OnInit {
  isLoading: boolean = true;
  courses: any[] = [];

  ngOnInit(): void {
    setTimeout(() => {
      this.courses = [
        { id: 101, name: 'Angular Fundamentals', code: 'CS101', credits: 3, gradeStatus: 'passed', isEnrolled: true },
        { id: 102, name: 'ASP.NET Core Web API', code: 'CS102', credits: 4, gradeStatus: 'pending', isEnrolled: false },
        { id: 103, name: 'Entity Framework Core', code: 'CS103', credits: 3, gradeStatus: 'passed', isEnrolled: true }
      ];
      this.isLoading = false;
    }, 1500);
  }

  trackByCourseId(index: number, course: any): number {
    return course.id;
  }
}
```

```html
<div class="course-list">
  <h2>Available Courses</h2>

  <p *ngIf="isLoading">Loading courses...</p>

  <div *ngIf="!isLoading">
    <div class="grid" *ngIf="courses.length > 0; else noCourses">
      <app-course-card
        *ngFor="let course of courses; trackBy: trackByCourseId"
        [course]="course">
      </app-course-card>
    </div>
  </div>

  <ng-template #noCourses>
    <p>No courses available.</p>
  </ng-template>
</div>
```
