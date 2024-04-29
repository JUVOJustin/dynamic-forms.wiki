## Filter single field

**Filter Hook:** `dynamic_forms/parse/field/name={field_name}`

**Description:**  
This filter allows modifications to individual form field attributes before they are added to the field list. The filter tag is dynamic, utilizing the name of the field being processed. Returning `false` instead of the `$field` will remove the field from the form.

**Usage Example:**  
```php
add_filter('dynamic_forms/parse/field/name=text_input', function($field, $post_id) {
    // modify $field as needed
    return $field;
}, 10, 2);
```

**Parameters:**
* `$field` (array): The current form field data array.
* `$post_id` (int): The post ID associated with the form.

## Filter all fields

**Filter Hook:** `dynamic_forms/parse/fields/`

**Description:**  
This filter is applied to the entire array of form fields after they have been processed and compiled, but before they are returned by the parse_fields method. It provides an opportunity to adjust the complete list of fields.

**Usage Example:**  
```php
add_filter('dynamic_forms/parse/fields/', function($fields, $post_id) {
    // modify $fields as needed
    return $fields;
}, 10, 2);
```

**Parameters:**
* `$fields` (array): Array of all the processed fields of the form.
* `$post_id` (int): The post ID associated with the form.

## Filter field value before validation

**Filter Hook:** `dynamic_forms/validation/before/val/name={field_name}`

**Description:**  
This filter is applied to the value of a field before the validation process begins. It allows for modification of the field value based on specific conditions or custom logic before any standard validation rules are applied. The filter tag uses the name of the field.

**Usage Example:**  
```php
add_filter('dynamic_forms/validation/before/val/name=email', function($val, $field, $post_id) {
    // Modify $val if necessary
    return $val;
}, 10, 3);
```

**Parameters:**
* `$val` (mixed): The current value of the field.
* `$field` (array): The complete field array.
* `$post_id` (int): The post ID associated with the form.

## Add custom field validation

**Filter Hook:** `dynamic_forms/validation/name={field_name}`

**Description:**  
This filter allows for adding custom validation errors or modifying existing ones after the field has undergone initial validation rules, but before the final value is set. This enables the introduction of complex validation criteria specific to the field.

**Usage Example:**  
```php
add_filter('dynamic_forms/validation/name=text_input', function($error, $field, $post_id) {
    // Add custom errors or modify the $error object
    return $error;
}, 10, 3);
```

**Parameters:**
* `$error` (WP_Error): The WP_Error object that may already contain errors from initial validation.
* `$field` (array): The complete field array.
* `$post_id` (int): The post ID associated with the form.

## Modify field after valdiation

**Filter Hook:** `dynamic_forms/validation/after/field/name={field_name}`

**Description:**  
This filter is executed after the entire field validation process is completed. It allows for final adjustments to the field array and can be used to set additional data or alter the field based on the outcome of the validation.

**Usage Example:**  
```php
add_filter('dynamic_forms/validation/after/field/name=email', function($field, $error, $post_id) {
    // Adjust the field array or react to validation outcomes
    return $field;
}, 10, 3);
```

**Parameters:**
* `$field` (array): The complete field array after validation.
* `$error` (WP_Error): The WP_Error object containing any validation errors.
* `$post_id` (int): The post ID associated with the form.