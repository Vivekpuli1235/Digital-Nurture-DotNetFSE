# Hands-On 4: Template-Driven Forms & Validation

**Goal:** Build a Student Enrollment Request form using template-driven forms, add built-in validation (`required`, `minlength`, `email`), display contextual error messages, and handle form submission and reset.

**Steps:**
1. Generate `EnrollmentFormComponent`: `ng generate component pages/enrollment-form`.
2. Import `FormsModule` in component imports.
3. Construct template-driven form using `#enrollForm="ngForm"` and `(ngSubmit)="onSubmit(enrollForm)"`.
4. Add input fields: `studentName`, `studentEmail`, `courseId`, `preferredSemester`, `agreeToTerms`.
5. Add validation error messages and submit/reset button handlers.

```bash
ng generate component pages/enrollment-form
```

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule, NgForm } from '@angular/forms';

@Component({
  selector: 'app-enrollment-form',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './enrollment-form.component.html',
  styleUrl: './enrollment-form.component.css'
})
export class EnrollmentFormComponent {
  submitted: boolean = false;

  onSubmit(form: NgForm): void {
    if (form.valid) {
      console.log('Form Submitted!', form.value);
      this.submitted = true;
    }
  }

  onReset(form: NgForm): void {
    form.resetForm();
    this.submitted = false;
  }
}
```

```html
<div class="form-container">
  <h2>Student Course Enrollment</h2>

  <div *ngIf="submitted" class="alert alert-success">
    Enrollment request submitted successfully!
  </div>

  <form #enrollForm="ngForm" (ngSubmit)="onSubmit(enrollForm)">
    <div class="form-group">
      <label>Student Name</label>
      <input type="text" name="studentName" ngModel required minlength="3" #nameCtrl="ngModel" class="form-control">
      <span *ngIf="nameCtrl.touched && nameCtrl.errors?.['required']" class="error">Name is required</span>
      <span *ngIf="nameCtrl.touched && nameCtrl.errors?.['minlength']" class="error">Name must be at least 3 characters</span>
    </div>

    <div class="form-group">
      <label>Student Email</label>
      <input type="email" name="studentEmail" ngModel required email #emailCtrl="ngModel" class="form-control">
      <span *ngIf="emailCtrl.touched && emailCtrl.errors?.['required']" class="error">Email is required</span>
      <span *ngIf="emailCtrl.touched && emailCtrl.errors?.['email']" class="error">Invalid email format</span>
    </div>

    <div class="form-group">
      <label>Course ID</label>
      <input type="number" name="courseId" ngModel required #courseCtrl="ngModel" class="form-control">
      <span *ngIf="courseCtrl.touched && courseCtrl.errors?.['required']" class="error">Course ID is required</span>
    </div>

    <div class="form-group">
      <label>Preferred Semester</label>
      <select name="preferredSemester" ngModel required class="form-control">
        <option value="Odd">Odd Semester</option>
        <option value="Even">Even Semester</option>
      </select>
    </div>

    <div class="form-group checkbox">
      <label>
        <input type="checkbox" name="agreeToTerms" ngModel required>
        I agree to the enrollment terms and conditions
      </label>
    </div>

    <button type="submit" [disabled]="enrollForm.invalid">Submit</button>
    <button type="button" (click)="onReset(enrollForm)">Reset</button>
  </form>
</div>
```

```css
.form-container {
  max-width: 500px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

.form-group {
  margin-bottom: 15px;
}

.form-control.ng-invalid.ng-touched {
  border-color: red;
}

.form-control.ng-valid.ng-touched {
  border-color: green;
}

.error {
  color: red;
  font-size: 12px;
  display: block;
}
```
