---
name: primeng-angular
description: >
  Expert guidance for building Angular applications with PrimeNG UI component library.
  Use this skill whenever the user mentions PrimeNG, p-button, p-table, p-dialog, p-dropdown,
  p-calendar, p-chart, p-tree, p-menu, p-toast, providePrimeNG, PrimeIcons, PassThrough (pt),
  design tokens, Aura/Material/Lara/Nora themes, or any p-* component in an Angular project.
  Also trigger when the user asks how to install, configure, theme, or style a PrimeNG component,
  or wants to customize PrimeNG with Tailwind CSS, dark mode, or CSS layers.
---

# PrimeNG + Angular Skill

Comprehensive guide for implementing PrimeNG components, theming, configuration and best practices in Angular applications.

---

## 1. Installation & Setup

### Install packages
```bash
npm install primeng @primeuix/themes primeicons
```

### app.config.ts (Standalone / Angular 17+)
```typescript
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
import { providePrimeNG } from 'primeng/config';
import Aura from '@primeuix/themes/aura';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideAnimationsAsync(),
    providePrimeNG({
      theme: {
        preset: Aura,
        options: {
          prefix: 'p',
          darkModeSelector: 'system', // or '.app-dark'
          cssLayer: false
        }
      },
      ripple: true
    })
  ]
};
```

### styles.scss — import PrimeIcons
```scss
@import "primeicons/primeicons.css";
```

### NgModule-based apps (Angular < 17)
```typescript
// app.module.ts
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
// Import each module individually, e.g.:
import { ButtonModule } from 'primeng/button';
import { TableModule } from 'primeng/table';

@NgModule({
  imports: [BrowserAnimationsModule, ButtonModule, TableModule, ...]
})
```

---

## 2. Theming & Design Tokens

### Available presets
| Preset | Description |
|--------|-------------|
| `Aura` | PrimeTek's own design vision |
| `Material` | Google Material Design v2 |
| `Lara` | Bootstrap-inspired |
| `Nora` | Enterprise style |

### Switch preset at runtime
```typescript
import { usePreset } from 'primeng/themes';
import Material from '@primeuix/themes/material';
usePreset(Material);
```

### Customize a preset with `definePreset`
```typescript
import { definePreset } from 'primeng/themes';
import Aura from '@primeuix/themes/aura';

const MyPreset = definePreset(Aura, {
  semantic: {
    primary: {
      50:  '{indigo.50}',
      500: '{indigo.500}',
      900: '{indigo.900}'
    },
    colorScheme: {
      light: { surface: { 0: '#ffffff', 900: '{zinc.900}' } },
      dark:  { surface: { 0: '{slate.950}', 900: '{slate.100}' } }
    }
  },
  components: {
    button: {
      borderRadius: '2rem'  // pill buttons
    },
    card: {
      shadow: '0 4px 24px rgba(0,0,0,.12)'
    }
  }
});

// Then use MyPreset in providePrimeNG({ theme: { preset: MyPreset } })
```

### Dark mode toggle
```typescript
// In your component
toggleDark() {
  document.documentElement.classList.toggle('app-dark');
}
// In providePrimeNG: darkModeSelector: '.app-dark'
```

### Scoped tokens on a single component
```html
<!-- Only THIS button gets the custom token -->
<p-button [dt]="{ root: { borderRadius: '2rem' } }" label="Pill" />
```

### Update tokens at runtime
```typescript
import { updatePreset, updatePrimaryPalette } from 'primeng/themes';
updatePrimaryPalette({ 500: '#6366f1', 600: '#4f46e5' });
```

### CSS Layers (optional, helps override specificity)
```typescript
providePrimeNG({ theme: { preset: Aura, options: { cssLayer: true } } })
```
```scss
// styles.scss
@layer reset, primeng, overrides;
@import "tailwindcss" layer(reset);
```

---

## 3. Pass Through (PT) — Deep Customization

PT lets you inject arbitrary HTML attributes, classes, or event listeners into any internal DOM element of a component **without touching its public API**.

```html
<!-- Inline PT -->
<p-panel
  header="Stats"
  [pt]="{
    header: { class: 'bg-primary text-white rounded-t-lg' },
    content: { class: 'p-6' },
    title: { 'data-testid': 'panel-title' }
  }"
/>
```

### Global PT in app.config.ts
```typescript
providePrimeNG({
  theme: { preset: Aura },
  pt: {
    button: {
      root: { class: 'font-semibold' }
    },
    inputtext: {
      root: { class: 'w-full' }
    }
  }
})
```

### PT with function (access component state)
```typescript
[pt]="{ root: (ctx) => ({ class: ctx.props.disabled ? 'opacity-40' : '' }) }"
```

### PC-prefix for nested PrimeNG components
Some components embed other PrimeNG components internally. Use `pc` prefix:
```html
<p-autocomplete [pt]="{ pcInput: { root: { class: 'border-2 border-primary' } } }" />
```

---

## 4. Component Reference

### Inputs & Forms
| Component | Import | Selector |
|-----------|--------|----------|
| InputText | `primeng/inputtext` | `<input pInputText>` |
| Textarea | `primeng/textarea` | `<textarea pTextarea>` |
| InputNumber | `primeng/inputnumber` | `<p-inputnumber>` |
| Password | `primeng/password` | `<p-password>` |
| Dropdown/Select | `primeng/select` | `<p-select>` |
| MultiSelect | `primeng/multiselect` | `<p-multiselect>` |
| Calendar/DatePicker | `primeng/datepicker` | `<p-datepicker>` |
| Checkbox | `primeng/checkbox` | `<p-checkbox>` |
| RadioButton | `primeng/radiobutton` | `<p-radiobutton>` |
| ToggleSwitch | `primeng/toggleswitch` | `<p-toggleswitch>` |
| Slider | `primeng/slider` | `<p-slider>` |
| AutoComplete | `primeng/autocomplete` | `<p-autocomplete>` |
| Editor | `primeng/editor` | `<p-editor>` |
| Rating | `primeng/rating` | `<p-rating>` |

**Reactive Forms pattern:**
```typescript
import { FormBuilder, Validators, ReactiveFormsModule } from '@angular/forms';
import { Select } from 'primeng/select';

// component
form = this.fb.group({
  name: ['', Validators.required],
  country: [null, Validators.required]
});
```
```html
<form [formGroup]="form">
  <input pInputText formControlName="name" />
  <p-select formControlName="country" [options]="countries" optionLabel="name" />
</form>
```

---

### Buttons
```typescript
import { ButtonModule } from 'primeng/button';
// or standalone:
import { Button } from 'primeng/button';
```
```html
<p-button label="Save" icon="pi pi-save" severity="success" />
<p-button label="Delete" icon="pi pi-trash" severity="danger" [outlined]="true" />
<p-button label="Loading" [loading]="isSaving" />
<!-- directive form -->
<button pButton icon="pi pi-check" label="Confirm"></button>
```

**Severities:** `primary` `secondary` `success` `info` `warn` `danger` `contrast` `help`

---

### Data Table (p-table)
```typescript
import { TableModule } from 'primeng/table';
```
```html
<p-table
  [value]="products"
  [paginator]="true"
  [rows]="10"
  [rowsPerPageOptions]="[10, 25, 50]"
  [sortField]="'name'"
  [sortOrder]="1"
  [globalFilterFields]="['name','category']"
  selectionMode="multiple"
  [(selection)]="selectedProducts"
  dataKey="id"
  styleClass="p-datatable-striped"
>
  <ng-template pTemplate="caption">
    <input pInputText (input)="dt.filterGlobal($event.target.value, 'contains')" placeholder="Search…" />
  </ng-template>
  <ng-template pTemplate="header">
    <tr>
      <th pSortableColumn="name">Name <p-sortIcon field="name"/></th>
      <th pSortableColumn="price">Price <p-sortIcon field="price"/></th>
      <th>Actions</th>
    </tr>
  </ng-template>
  <ng-template pTemplate="body" let-product>
    <tr [pSelectableRow]="product">
      <td>{{ product.name }}</td>
      <td>{{ product.price | currency }}</td>
      <td>
        <p-button icon="pi pi-pencil" [rounded]="true" severity="info" />
        <p-button icon="pi pi-trash" [rounded]="true" severity="danger" />
      </td>
    </tr>
  </ng-template>
</p-table>
```

**Lazy loading (server-side):**
```typescript
onLazyLoad(event: TableLazyLoadEvent) {
  // event.first, event.rows, event.sortField, event.filters
  this.service.getProducts(event).subscribe(res => {
    this.products = res.data;
    this.totalRecords = res.total;
  });
}
```

---

### Overlay Components
```typescript
import { DialogModule } from 'primeng/dialog';
import { DynamicDialogModule, DialogService } from 'primeng/dynamicdialog';
import { SidebarModule } from 'primeng/sidebar';  // or DrawerModule
import { OverlayPanelModule } from 'primeng/overlaypanel';
import { TooltipModule } from 'primeng/tooltip';
```

**Dialog:**
```html
<p-button label="Open" (onClick)="visible = true" />
<p-dialog header="Confirm" [(visible)]="visible" [modal]="true" [style]="{ width: '450px' }">
  <p>Are you sure?</p>
  <ng-template pTemplate="footer">
    <p-button label="No" severity="secondary" (onClick)="visible = false" />
    <p-button label="Yes" (onClick)="confirm()" />
  </ng-template>
</p-dialog>
```

**Dynamic Dialog (programmatic):**
```typescript
constructor(private dialogService: DialogService) {}

open() {
  const ref = this.dialogService.open(MyFormComponent, {
    header: 'New User',
    width: '50%',
    data: { userId: 42 }
  });
  ref.onClose.subscribe(result => { /* handle result */ });
}
```

**Tooltip:**
```html
<p-button label="Info" pTooltip="Detailed info here" tooltipPosition="top" />
```

---

### Navigation & Menus
```typescript
import { MenuModule } from 'primeng/menu';
import { MenubarModule } from 'primeng/menubar';
import { BreadcrumbModule } from 'primeng/breadcrumb';
import { TabViewModule } from 'primeng/tabview'; // legacy
import { TabsModule } from 'primeng/tabs';        // new in v18
import { StepsModule } from 'primeng/steps';
import { PanelMenuModule } from 'primeng/panelmenu';
```

**MenuItem structure:**
```typescript
items: MenuItem[] = [
  { label: 'Dashboard', icon: 'pi pi-home', routerLink: '/dashboard' },
  { separator: true },
  { label: 'Settings', icon: 'pi pi-cog', items: [
    { label: 'Profile', icon: 'pi pi-user', command: () => this.goProfile() }
  ]}
];
```

**Menubar:**
```html
<p-menubar [model]="items">
  <ng-template pTemplate="start"><img src="logo.png" height="40"/></ng-template>
  <ng-template pTemplate="end"><input pInputText placeholder="Search"/></ng-template>
</p-menubar>
```

---

### Notifications
```typescript
import { ToastModule } from 'primeng/toast';
import { MessageService } from 'primeng/api';
import { ConfirmDialogModule } from 'primeng/confirmdialog';
import { ConfirmationService } from 'primeng/api';
```

**Toast setup:**
```typescript
// providers: [MessageService]
constructor(private messageService: MessageService) {}

showSuccess() {
  this.messageService.add({
    severity: 'success',
    summary: 'Saved',
    detail: 'Record saved successfully',
    life: 3000
  });
}
```
```html
<p-toast />  <!-- place once in root template -->
```

**ConfirmDialog:**
```typescript
// providers: [ConfirmationService]
constructor(private confirmationService: ConfirmationService) {}

deleteItem(item: any) {
  this.confirmationService.confirm({
    message: `Delete "${item.name}"?`,
    header: 'Confirm Delete',
    icon: 'pi pi-exclamation-triangle',
    accept: () => this.doDelete(item)
  });
}
```
```html
<p-confirmDialog />
```

---

### Data Display
```typescript
import { CardModule } from 'primeng/card';
import { PanelModule } from 'primeng/panel';
import { AccordionModule } from 'primeng/accordion';
import { TimelineModule } from 'primeng/timeline';
import { ChartModule } from 'primeng/chart';
import { TreeModule } from 'primeng/tree';
import { TreeTableModule } from 'primeng/treetable';
import { DataViewModule } from 'primeng/dataview';
import { VirtualScrollerModule } from 'primeng/virtualscroller';
```

**Chart (uses Chart.js):**
```html
<p-chart type="bar" [data]="chartData" [options]="chartOptions" />
```
```typescript
chartData = {
  labels: ['Jan','Feb','Mar'],
  datasets: [{ label: 'Sales', data: [65, 59, 80], backgroundColor: '#6366f1' }]
};
```

**Tree:**
```html
<p-tree [value]="treeNodes" selectionMode="single" [(selection)]="selectedNode">
  <ng-template let-node pTemplate="default">{{ node.label }}</ng-template>
</p-tree>
```

---

### File Upload
```typescript
import { FileUploadModule } from 'primeng/fileupload';
```
```html
<!-- Auto upload -->
<p-fileupload
  name="file"
  url="/api/upload"
  accept="image/*"
  [maxFileSize]="5000000"
  (onUpload)="onUpload($event)"
/>
<!-- Custom upload -->
<p-fileupload mode="basic" chooseLabel="Choose" [auto]="false" (onSelect)="onSelect($event)" />
```

---

## 5. Icons (PrimeIcons)

```html
<!-- Class syntax -->
<i class="pi pi-check" style="font-size: 1.5rem"></i>
<i class="pi pi-spin pi-spinner"></i>

<!-- With color -->
<i class="pi pi-heart" style="color: var(--p-red-500)"></i>
```

**PrimeIcons constants (programmatic):**
```typescript
import { PrimeIcons } from 'primeng/api';
icon = PrimeIcons.PENCIL; // 'pi pi-pencil'
```

Common icons: `pi-check` `pi-times` `pi-plus` `pi-trash` `pi-pencil` `pi-search` `pi-home` `pi-user` `pi-cog` `pi-bars` `pi-bell` `pi-save` `pi-download` `pi-upload` `pi-eye` `pi-filter` `pi-sort` `pi-refresh` `pi-spinner`

---

## 6. Standalone Component Pattern (Angular 17+)

Each PrimeNG component exports a standalone version. Import only what you use:

```typescript
import { Component } from '@angular/core';
import { Button } from 'primeng/button';
import { InputText } from 'primeng/inputtext';
import { Select } from 'primeng/select';
import { Toast } from 'primeng/toast';
import { MessageService } from 'primeng/api';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [FormsModule, Button, InputText, Select, Toast],
  providers: [MessageService],
  template: `
    <p-toast />
    <input pInputText [(ngModel)]="name" placeholder="Name" />
    <p-select [(ngModel)]="selected" [options]="opts" optionLabel="label" />
    <p-button label="Submit" (onClick)="save()" />
  `
})
export class ExampleComponent { ... }
```

---

## 7. Tailwind CSS Integration

Install the PrimeNG Tailwind plugin:
```bash
npm install tailwindcss-primeui
```

```javascript
// tailwind.config.js
import primeui from 'tailwindcss-primeui';
export default {
  content: ['./src/**/*.{html,ts}'],
  darkMode: ['selector', '[class="app-dark"]'],
  plugins: [primeui]
}
```

**Special Tailwind variants for PrimeNG states:**
```html
<p-button class="p-outlined:ring-2 p-disabled:cursor-not-allowed" label="Try me" />
```

**Unstyled mode with Tailwind:**
```typescript
providePrimeNG({
  unstyled: true,
  pt: {
    button: {
      root: 'bg-indigo-500 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded-full border-0 cursor-pointer'
    }
  }
})
```

---

## 8. Global Configuration Reference

```typescript
providePrimeNG({
  theme: {
    preset: Aura,
    options: {
      prefix: 'p',
      darkModeSelector: 'system',  // or '.app-dark' or 'none'
      cssLayer: false
    }
  },
  ripple: true,
  inputVariant: 'outlined',  // 'outlined' | 'filled'
  overlayAppendTo: 'body',
  zIndex: {
    modal: 1100,
    overlay: 1000,
    menu: 1000,
    tooltip: 1100
  },
  csp: { nonce: '...' },
  translation: {
    accept: 'Accept',
    reject: 'Reject',
    today: 'Today',
    clear: 'Clear'
  },
  pt: { /* global PassThrough */ }
})
```

**Runtime config update:**
```typescript
import { PrimeNG } from 'primeng/config';

constructor(private config: PrimeNG) {}
ngOnInit() {
  this.config.ripple.set(true);
  this.config.inputVariant.set('filled');
}
```

---

## 9. Common Patterns & Best Practices

### ✅ DO
- Import standalone components individually for better tree-shaking
- Use design tokens (`definePreset`) for theming rather than overriding CSS
- Use `pt` prop for DOM-level customization instead of `::ng-deep`
- Always add `provideAnimationsAsync()` before `providePrimeNG()`
- Place `<p-toast />` and `<p-confirmDialog />` once at the root component level
- Use `MessageService` and `ConfirmationService` from `primeng/api`

### ❌ AVOID
- `::ng-deep` — use PT or design tokens instead
- Importing entire modules when only one component is needed
- Forgetting `provideAnimationsAsync()` (causes animation warnings)
- Mixing old `PrimeNGConfig` API with the new `PrimeNG` service (v18+)

### Version-specific notes
- **PrimeNG v17+**: Standalone components, new theming system, `providePrimeNG`
- **PrimeNG v18+**: `p-select` replaces `p-dropdown`, `p-datepicker` replaces `p-calendar`, `p-tabs` replaces `p-tabview`, `p-drawer` replaces `p-sidebar`
- **PrimeNG v19+**: Fully standalone-first, signals-based config (`PrimeNG` service)

---

## 10. Quick Lookup — Component Import Paths

| Component | Import Path | Standalone Export |
|-----------|-------------|-------------------|
| Button | `primeng/button` | `Button` |
| InputText | `primeng/inputtext` | `InputText` |
| Select (Dropdown) | `primeng/select` | `Select` |
| MultiSelect | `primeng/multiselect` | `MultiSelect` |
| DatePicker | `primeng/datepicker` | `DatePicker` |
| Table | `primeng/table` | `Table` |
| Dialog | `primeng/dialog` | `Dialog` |
| DynamicDialog | `primeng/dynamicdialog` | `DynamicDialogModule` |
| Toast | `primeng/toast` | `Toast` |
| ConfirmDialog | `primeng/confirmdialog` | `ConfirmDialog` |
| Card | `primeng/card` | `Card` |
| Panel | `primeng/panel` | `Panel` |
| Menu | `primeng/menu` | `Menu` |
| Menubar | `primeng/menubar` | `Menubar` |
| Tabs | `primeng/tabs` | `Tabs` |
| Tree | `primeng/tree` | `Tree` |
| Chart | `primeng/chart` | `Chart` |
| FileUpload | `primeng/fileupload` | `FileUpload` |
| ProgressBar | `primeng/progressbar` | `ProgressBar` |
| Spinner/ProgressSpinner | `primeng/progressspinner` | `ProgressSpinner` |
| Tooltip | `primeng/tooltip` | `Tooltip` |
| Badge | `primeng/badge` | `BadgeModule` |
| Checkbox | `primeng/checkbox` | `Checkbox` |
| RadioButton | `primeng/radiobutton` | `RadioButton` |
| ToggleSwitch | `primeng/toggleswitch` | `ToggleSwitch` |
| Slider | `primeng/slider` | `Slider` |
| AutoComplete | `primeng/autocomplete` | `AutoComplete` |
| Accordion | `primeng/accordion` | `Accordion` |
| Breadcrumb | `primeng/breadcrumb` | `Breadcrumb` |
| Steps | `primeng/steps` | `Steps` |
| PanelMenu | `primeng/panelmenu` | `PanelMenu` |
| DataView | `primeng/dataview` | `DataView` |
| Drawer | `primeng/drawer` | `Drawer` |
| OverlayPanel | `primeng/overlaypanel` | `Popover` |
| Skeleton | `primeng/skeleton` | `Skeleton` |
| Tag | `primeng/tag` | `Tag` |
| Chip | `primeng/chip` | `Chip` |
| Avatar | `primeng/avatar` | `Avatar` |
| Divider | `primeng/divider` | `Divider` |
| Splitter | `primeng/splitter` | `Splitter` |
| ScrollPanel | `primeng/scrollpanel` | `ScrollPanel` |
| VirtualScroller | `primeng/virtualscroller` | `VirtualScroller` |
| ImageModule | `primeng/image` | `ImageModule` |
| GalleriaModule | `primeng/galleria` | `GalleriaModule` |
| InplaceModule | `primeng/inplace` | `InplaceModule` |
| MessageService | `primeng/api` | — |
| ConfirmationService | `primeng/api` | — |
| MenuItem | `primeng/api` | — |
| PrimeIcons | `primeng/api` | — |
| DialogService | `primeng/dynamicdialog` | — |
