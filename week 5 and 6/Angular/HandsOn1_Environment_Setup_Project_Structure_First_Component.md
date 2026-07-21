# Hands-On 1: Environment Setup, Project Structure & First Component

```bash
npm install -g @angular/cli
ng new student-course-portal --routing --style=css
cd student-course-portal
ng generate component components/header
ng generate component pages/home
ng generate component pages/course-list
ng generate component pages/student-profile
```

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-header',
  standalone: true,
  templateUrl: './header.component.html',
  styleUrl: './header.component.css'
})
export class HeaderComponent {}
```

```html
<nav class="navbar">
  <span class="brand">Student Course Portal</span>
  <ul class="nav-links">
    <li><a href="#">Home</a></li>
    <li><a href="#">Courses</a></li>
    <li><a href="#">Profile</a></li>
  </ul>
</nav>
```

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-home',
  standalone: true,
  templateUrl: './home.component.html',
  styleUrl: './home.component.css'
})
export class HomeComponent {
  coursesAvailable: number = 12;
  enrolledCount: number = 3;
  gpa: number = 3.8;
}
```

```html
<div class="home-container">
  <h1>Welcome to Student Course Portal</h1>
  <p>Browse available courses, manage your enrollments, and track academic progress.</p>

  <div class="stats-row">
    <div class="stat-card">Courses Available: {{ coursesAvailable }}</div>
    <div class="stat-card">Enrolled: {{ enrolledCount }}</div>
    <div class="stat-card">GPA: {{ gpa }}</div>
  </div>
</div>
```

```typescript
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';
import { HeaderComponent } from './components/header/header.component';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, HeaderComponent],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css'
})
export class AppComponent {
  title = 'student-course-portal';
}
```

```html
<app-header></app-header>
<main>
  <router-outlet></router-outlet>
</main>
```
