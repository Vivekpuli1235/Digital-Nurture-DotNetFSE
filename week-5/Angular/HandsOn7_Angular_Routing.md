# Hands-On 7: Angular Routing — Guards, Lazy Loading & Route Data

**Goal:** Configure SPA routes, dynamic route parameters (`:id`), query parameters, nested routes, lazy loading feature modules, and route guards (`canActivate`, `canDeactivate`).

**Steps:**
1. Configure routes in `app.routes.ts`.
2. Create `CourseDetailComponent`: `ng generate component pages/course-detail`.
3. Create `AuthGuard` (`canActivate`) and `UnsavedChangesGuard` (`canDeactivate`).
4. Set up lazy loading for `/enroll` route.

```bash
ng generate component pages/course-detail
ng generate guard guards/auth
ng generate guard guards/unsaved-changes
ng generate module features/enrollment --routing
```

```typescript
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';

export const authGuard: CanActivateFn = (route, state) => {
  const router = inject(Router);
  const isLoggedIn = true;

  if (isLoggedIn) {
    return true;
  }
  router.navigate(['/']);
  return false;
};
```

```typescript
import { CanDeactivateFn } from '@angular/router';

export interface CanComponentDeactivate {
  canDeactivate: () => boolean | Promise<boolean>;
}

export const unsavedChangesGuard: CanDeactivateFn<CanComponentDeactivate> = (component) => {
  return component.canDeactivate ? component.canDeactivate() : true;
};
```

```typescript
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ActivatedRoute } from '@angular/router';
import { CourseService } from '../../services/course.service';
import { Course } from '../../models/course.model';

@Component({
  selector: 'app-course-detail',
  standalone: true,
  imports: [CommonModule],
  templateUrl: './course-detail.component.html',
  styleUrl: './course-detail.component.css'
})
export class CourseDetailComponent implements OnInit {
  course: Course | undefined;

  constructor(
    private route: ActivatedRoute,
    private courseService: CourseService
  ) {}

  ngOnInit(): void {
    const idParam = this.route.snapshot.paramMap.get('id');
    if (idParam) {
      const id = Number(idParam);
      this.course = this.courseService.getCourseById(id);
    }
  }
}
```

```typescript
import { Routes } from '@angular/router';
import { HomeComponent } from './pages/home/home.component';
import { CourseListComponent } from './pages/course-list/course-list.component';
import { CourseDetailComponent } from './pages/course-detail/course-detail.component';
import { StudentProfileComponent } from './pages/student-profile/student-profile.component';
import { authGuard } from './guards/auth.guard';

export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'courses', component: CourseListComponent },
  { path: 'courses/:id', component: CourseDetailComponent },
  { path: 'profile', component: StudentProfileComponent, canActivate: [authGuard] },
  {
    path: 'enroll',
    loadChildren: () => import('./features/enrollment/enrollment.module').then(m => m.EnrollmentModule)
  },
  { path: '**', redirectTo: '' }
];
```
