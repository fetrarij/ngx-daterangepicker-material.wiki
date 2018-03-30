
1. Run `npm install ngx-daterangepicker-material --save `
2. import **NgxDaterangepickerMd** to your **@NgModule** like example below

```javascript
import { NgModule } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { BrowserModule } from '@angular/platform-browser';
import { App } from './app';
import { NgxDaterangepickerMd } from 'ngx-daterangepicker-material';
 
@NgModule({
    imports:      [BrowserModule, FormsModule, NgxDaterangepickerMd],
    declarations: [App],
    bootstrap:    [App]
})
export class AppModule {}
```
3. Use it in our component:

```typescript
@Component({
  selector: 'ngx-root',
  template: `<input type="text" ngxDaterangepickerMd [(ngModel)]="selected" class="form-control"/>`
})

export class AppComponent {
    selected = {startDate: moment(), endDate: moment().add('3', 'days')};
}

```
