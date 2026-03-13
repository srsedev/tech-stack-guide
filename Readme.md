# OpenCart 4.x — Knowledge & Experience Prep Guide

Quick-reference guide to brush up on before the meeting and the first projects.

---

## 1. Architecture Overview (MVC-L)

OpenCart 4.x uses **MVC-L** (Model-View-Controller-Language):

| Layer      | Role                                | Location Example                          |
|------------|-------------------------------------|-------------------------------------------|
| Model      | Database queries, data logic        | `catalog/model/catalog/product.php`       |
| View       | Twig templates for UI               | `catalog/view/template/product/product.twig` |
| Controller | Business logic, routes requests     | `catalog/controller/product/product.php`  |
| Language   | Translation strings (multilingual)  | `catalog/language/en-gb/product/product.php` |

**Two sections:** `admin/` (backend) and `catalog/` (frontend), each with their own MVC-L structure.

---

## 2. Key Technical Stack

| Technology     | Details                                      |
|----------------|----------------------------------------------|
| PHP            | 8.0+ (optimized for 8.2+, backward compat 7.4+) |
| Database       | MySQL 5.7+ / MariaDB 10.x                   |
| Templating     | Twig (replaced the old PHP template system)  |
| Frontend JS    | jQuery (still core), ES6+ support added      |
| CSS Framework  | Bootstrap 5                                  |
| API            | RESTful API with JWT authentication          |
| Package Mgmt   | Composer for PHP dependencies                |
| Standards      | PSR-1, PSR-4, PSR-12 compliance              |

---

## 3. Extension/Module Development

### Directory Structure for a Custom Module
```
extension/myextension/
├── admin/
│   ├── controller/module/mymodule.php
│   ├── model/module/mymodule.php
│   ├── language/en-gb/module/mymodule.php
│   └── view/template/module/mymodule.twig
├── catalog/
│   ├── controller/module/mymodule.php
│   ├── model/module/mymodule.php
│   ├── language/en-gb/module/mymodule.php
│   └── view/template/module/mymodule.twig
└── install.json
```

### install.json (Required)
```json
{
  "name": "My Module",
  "version": "1.0.0",
  "author": "",
  "link": ""
}
```

### Controller Pattern
```php
<?php
namespace Opencart\Catalog\Controller\Extension\Myextension\Module;

class Mymodule extends \Opencart\System\Engine\Controller {
    public function index(): string {
        $this->load->language('extension/myextension/module/mymodule');
        $this->load->model('extension/myextension/module/mymodule');

        $data['heading_title'] = $this->language->get('heading_title');
        $data['items'] = $this->model_extension_myextension_module_mymodule->getItems();

        return $this->load->view('extension/myextension/module/mymodule', $data);
    }
}
```

### Model Pattern
```php
<?php
namespace Opencart\Catalog\Model\Extension\Myextension\Module;

class Mymodule extends \Opencart\System\Engine\Model {
    public function getItems(): array {
        $query = $this->db->query("SELECT * FROM `" . DB_PREFIX . "my_table` WHERE `status` = '1'");
        return $query->rows;
    }
}
```

### Twig Template Basics
```twig
{{ heading_title }}

{% for item in items %}
<div class="card">
    <h3>{{ item.name }}</h3>
    <p>{{ item.description|raw }}</p>
</div>
{% endfor %}
```

---

## 4. Events System (No Core File Edits)

OpenCart 4.x uses events to hook into the application lifecycle without modifying core files:

```php
// Register an event in your install method
$this->model_setting_event->addEvent([
    'code'        => 'myextension_mymodule',
    'description' => 'My custom event',
    'trigger'     => 'catalog/controller/product/product/before',
    'action'      => 'extension/myextension/module/mymodule.eventHandler',
    'status'      => 1,
    'sort_order'  => 1
]);
```

**Event types:** `before` (modify input), `after` (modify output)

---

## 5. OCMOD — XML-Based Core Modifications

For modifying core files without touching them directly:

```xml
<?xml version="1.0" encoding="utf-8"?>
<modification>
    <name>My Modification</name>
    <version>1.0.0</version>
    <author></author>
    <file path="catalog/controller/common/home.php">
        <operation>
            <search><![CDATA[public function index()]]></search>
            <add position="after"><![CDATA[
                // Custom code injected here
            ]]></add>
        </operation>
    </file>
</modification>
```

---

## 6. Mobile-Friendly Development Checklist

Since Client specifically asked about mobile optimization:

- [ ] Use Bootstrap 5 responsive grid (already in OC4 default theme)
- [ ] Test all pages at 320px, 375px, 768px, 1024px breakpoints
- [ ] Optimize images (WebP format, lazy loading)
- [ ] Minimize render-blocking CSS/JS
- [ ] Touch-friendly UI (min 44px tap targets)
- [ ] Test Core Web Vitals (LCP < 2.5s, FID < 100ms, CLS < 0.1)
- [ ] Use `<meta name="viewport" content="width=device-width, initial-scale=1">`
- [ ] Consider AMP for key landing pages if marketing team needs it

---

## 7. jQuery Quick Reference

Client confirmed jQuery is part of the stack. Key patterns used in OpenCart:

```javascript
// AJAX call pattern in OpenCart
$.ajax({
    url: 'index.php?route=extension/myextension/module/mymodule.getData',
    type: 'POST',
    data: { product_id: id },
    dataType: 'json',
    success: function(json) {
        if (json.success) {
            // Handle response
        }
    },
    error: function(xhr, ajaxOptions, thrownError) {
        console.error(thrownError);
    }
});
```

---

## 8. Database Best Practices

```php
// Always use DB_PREFIX for table names
$this->db->query("SELECT * FROM `" . DB_PREFIX . "product`");

// Use prepared-style escaping
$this->db->query("INSERT INTO `" . DB_PREFIX . "my_table` SET
    `name` = '" . $this->db->escape($data['name']) . "',
    `status` = '" . (int)$data['status'] . "'
");
```

---

## 9. Useful OpenCart 4.x Objects Available in Controllers

| Object                | Access             | Purpose                         |
|-----------------------|--------------------|---------------------------------|
| Database              | `$this->db`        | Run SQL queries                 |
| Config                | `$this->config`    | Get store settings              |
| Session               | `$this->session`   | Session data                    |
| Request               | `$this->request`   | GET/POST data                   |
| Response              | `$this->response`  | Set output/headers              |
| Cart                  | `$this->cart`      | Cart operations                 |
| Customer              | `$this->customer`  | Logged-in customer data         |
| Cache                 | `$this->cache`     | Read/write cache                |
| Document              | `$this->document`  | Page title, meta, scripts, CSS  |

---

## 10. Talking Points for the Meeting

When discussing your experience, you can confidently reference:

- **MVC-L architecture** — you understand how OpenCart separates concerns and where each file type belongs
- **Custom module development** — you can build extensions from scratch following OC4 conventions
- **Events system** — you know how to extend functionality without modifying core files (important for maintainability and upgrades)
- **Twig templating** — you're comfortable building responsive, clean frontend templates
- **Performance optimization** — lazy loading, caching, query optimization, Core Web Vitals
- **Mobile-first approach** — Bootstrap 5 responsive design, touch-friendly interfaces
- **jQuery/AJAX** — comfortable with the frontend JS patterns OpenCart uses
- **Clean, maintainable code** — PSR standards, proper namespacing, documented modules

---

**Last updated:** March 13, 2026 — Pre-meeting prep
