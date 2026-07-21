# Hands-On 5: Reactive Forms — FormBuilder, FormGroup, FormArray & Custom Validators

**Goal:** Build a Reactive Form using `FormBuilder`, implement custom synchronous and asynchronous validators, and manage dynamic inputs with `FormArray`.

**Steps:**
1. Generate `ReactiveEnrollmentFormComponent`: `ng generate component pages/reactive-enrollment-form`.
2. Build custom validator `noCourseCode` (disallow codes starting with 'XX') and async validator `simulateEmailCheck` (check if email is taken after 800ms).
3. Build reactive form with `FormBuilder` and dynamic `additionalCourses` using `FormArray`.

```bash
ng generate component pages/reactive-enrollment-form
```

```typescript
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function noCourseCodeValidator(control: AbstractControl): ValidationErrors | null {
  const value = String(control.value || '');
  if (value.startsWith('XX')) {
    return { noCourseCode: true };
  }
  return null;
}

export function simulateEmailCheck(control: AbstractControl): Promise<ValidationErrors | null> {
  return new Promise((resolve) => {
    setTimeout(() => {
      if (control.value && control.value.includes('test@')) {
        resolve({ emailTaken: true });
      } else {
        resolve(null);
      }
    }, 800);
  });
}
```

```typescript
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormBuilder, FormGroup, FormArray, FormControl, ReactiveFormsModule, Validators } from '@angular/forms';
import { noCourseCodeValidator, simulateEmailCheck } from '../../validators/custom-validators';

@Component({
  selector: 'app-reactive-enrollment-form',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  templateUrl: './reactive-enrollment-form.component.html',
  styleUrl: './reactive-enrollment-form.component.css'
})
export class ReactiveEnrollmentFormComponent implements OnInit {
  enrollForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.enrollForm = this.fb.group({
      studentName: ['', [Validators.required, Validators.minLength(3)]],
      studentEmail: ['', [Validators.required, Validators.email], [simulateEmailCheck]],
      courseId: ['', [Validators.required, noCourseCodeValidator]],
      preferredSemester: ['Odd', Validators.required],
      agreeToTerms: [false, Validators.requiredTrue],
      additionalCourses: this.fb.array([])
    });
  }

  get additionalCourses(): FormArray {
    return this.enrollForm.get('additionalCourses') as FormArray;
  }

  addCourse(): void {
    this.additionalCourses.push(this.fb.control('', Validators.required));
  }

  removeCourse(index: number): void {
    this.additionalCourses.removeAt(index);
  }

  onSubmit(): void {
    if (this.enrollForm.valid) {
      console.log('Form Value:', this.enrollForm.value);
      console.log('Raw Value:', this.enrollForm.getRawValue());
    }
  }
}
```

```html
<div class="form-container">
  <h2>Reactive Enrollment Form</h2>

  <form [formGroup]="enrollForm" (ngSubmit)="onSubmit()">
    <div class="form-group">
      <label>Student Name</label>
      <input type="text" formControlName="studentName" class="form-control">
    </div>

    <div class="form-group">
      <label>Student Email</label>
      <input type="email" formControlName="studentEmail" class="form-control">
      <span *ngIf="enrollForm.get('studentEmail')?.errors?.['emailTaken']" class="error">
        Email is already taken.
      </span>
    </div>

    <div class="form-group">
      <label>Course ID</label>
      <input type="text" formControlName="courseId" class="form-control">
      <span *ngIf="enrollForm.get('courseId')?.errors?.['noCourseCode']" class="error">
        Course code starting with XX is not allowed.
      </span>
    </div>

    <div class="form-group">
      <label>Additional Courses</label>
      <button type="button" (click)="addCourse()">Add Another Course</button>

      <div formArrayName="additionalCourses">
        <div *ngFor="let ctrl of additionalCourses.controls; let i = index" class="array-item">
          <input [formControlName]="i" class="form-control">
          <button type="button" (click)="removeCourse(i)">Remove</button>
        </div>
      </div>
    </div>

    <button type="submit" [disabled]="enrollForm.invalid">Submit</button>
  </form>
</div>
```
