# Hands-On 8: HTTP Client — API Integration, Observables & Interceptors

**Goal:** Integrate Angular `HttpClient` with REST API (JSON Server), use RxJS operators (`map`, `catchError`, `tap`, `retry`, `switchMap`), and build HTTP interceptors (`auth`, `error-handler`, `loading`).

**Steps:**
1. Install and start `json-server`: `npm install -g json-server`, `json-server --watch db.json --port 3000`.
2. Refactor `CourseService` to use `HttpClient` for GET, POST, PUT, DELETE.
3. Apply RxJS operators for data transformation, side effects, retry logic, and error handling.
4. Implement HTTP Interceptors (`AuthInterceptor`, `ErrorHandlerInterceptor`, `LoadingInterceptor`).

```bash
npm install -g json-server
json-server --watch db.json --port 3000
```

```json
{
  "courses": [
    { "id": 101, "name": "Angular Fundamentals", "code": "CS101", "credits": 3, "gradeStatus": "passed" },
    { "id": 102, "name": "ASP.NET Core Web API", "code": "CS102", "credits": 4, "gradeStatus": "pending" },
    { "id": 103, "name": "Entity Framework Core", "code": "CS103", "credits": 3, "gradeStatus": "passed" }
  ]
}
```

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { map, catchError, tap, retry, switchMap } from 'rxjs/operators';
import { Course } from '../models/course.model';

@Injectable({
  providedIn: 'root'
})
export class CourseService {
  private apiUrl = 'http://localhost:3000/courses';

  constructor(private http: HttpClient) {}

  getCourses(): Observable<Course[]> {
    return this.http.get<Course[]>(this.apiUrl).pipe(
      tap(courses => console.log('Courses loaded:', courses.length)),
      map(courses => courses.filter(c => c.credits > 0)),
      retry(2),
      catchError(err => {
        console.error('HTTP Error:', err);
        return throwError(() => new Error('Failed to load courses. Please try again.'));
      })
    );
  }

  getCourseById(id: number): Observable<Course> {
    return this.http.get<Course>(`${this.apiUrl}/${id}`);
  }

  createCourse(course: Omit<Course, 'id'>): Observable<Course> {
    return this.http.post<Course>(this.apiUrl, course);
  }

  updateCourse(id: number, course: Course): Observable<Course> {
    return this.http.put<Course>(`${this.apiUrl}/${id}`, course);
  }

  deleteCourse(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}
```

```typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const authReq = req.clone({
    setHeaders: {
      Authorization: 'Bearer mock-token-12345'
    }
  });
  return next(authReq);
};
```

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';

export const errorHandlerInterceptor: HttpInterceptorFn = (req, next) => {
  return next(req).pipe(
    catchError(error => {
      if (error.status === 401) {
        console.error('Unauthorized request - redirecting to login');
      } else if (error.status === 500) {
        console.error('Server error occurred');
      }
      return throwError(() => error);
    })
  );
};
```

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { authInterceptor } from './interceptors/auth.interceptor';
import { errorHandlerInterceptor } from './interceptors/error-handler.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, errorHandlerInterceptor])
    )
  ]
};
```
