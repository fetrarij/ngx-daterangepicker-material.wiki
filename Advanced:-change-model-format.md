The default model's format is: `{startDate: Moment, endDate: Moment}`

To change this, you can specify with **startKey** and **endKey**

eg:

```html
<input type="text" ngxDaterangepickerMd startKey="start_at" endKey="end_at" [(ngModel)]="selected" class="form-control"/>
```
```typescript
export class AppComponent {
    selected = {start_at: moment(), end_at: moment().add('3', 'days')};
}
```