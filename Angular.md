### Directives
**Component:** When you code @Component decorator and set the property selector, the value defined in the selector property will be the directive component.
Example:

```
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
*Got it from* https://chat.openai.com/


