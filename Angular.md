### Directives
**Component:** When you code @Component decorator and set the property selector, the value defined in the selector property will be the directive component.
Example:

```js
import { Component } from '@angular/core';
@Component({
  selector: 'app-example',
  templateUrl: './example.component.html',
  styleUrls: ['./example.component.css']
})
export class ExampleComponent {
  // Component logic here
}
```
**Got it from** https://chat.openai.com/

**Attribute:** This directive changes the behavior or appearance of an element, component, or another directive.

**Structural:** This one removes or adds elements from the DOM. There are some structural directives for default such as ngIf, ngFor, ngSwitch, and you can customize your structural directives.
Example:
```html
<div *ngIf="isVisible">Visible Content</div>

<ul>
  <li *ngFor="let item of items">{{ item }}</li>
</ul>

<div [ngSwitch]="value">
  <div *ngSwitchCase="'case1'">Case 1</div>
  <div *ngSwitchCase="'case2'">Case 2</div>
  <div *ngSwitchDefault>Default Case</div>
</div>
```

**Customization:** You need to use the decorator @Directive, and add it in the declaration section defined in the module. 

### Pipe
It shows a text in different formats (dates, numbers, currencies...). 

**Customization:** If you want to customize it, you must implement the decorator @Pipe and add the class to the module, in the declarations list.
