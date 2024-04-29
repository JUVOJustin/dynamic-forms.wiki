# Integrating Blocked Dates in Easepicker

## Overview

This guide explains how to add blocked dates to a datepicker field in your forms using the `easepicker` library. Blocked dates are dates that the user cannot select, typically because they are already booked or unavailable.

## Code Implementation

### Adding Blocked Dates

To add blocked dates to a datepicker field, you can use a filter in your plugin to modify the `bookedDates` property of the datepicker configuration. Here's a step-by-step example:

### 1. Define the Filter Function

Create a function that will modify the datepicker field to include blocked dates. This function retrieves blocked dates data, which could be hardcoded, retrieved from a database, or based on other logic, and then applies it to the field's configuration.

```php
/**
 * Add the blocked dates to the datepicker field.
 *
 * @param array $field The datepicker field configuration.
 * @param int $post_id The post ID associated with the form.
 * @return array The modified field configuration.
 */
public function set_blocked_dates(array $field, int $post_id): array {
    // Example: Fetch blocked dates from a database or define them manually
    $blocked_dates = ['2023-12-25', '2023-12-31'];  // Example blocked dates

    // Assign blocked dates to the field configuration
    $field['bookedDates'] = $blocked_dates;

    return $field;
}
``` 

### 2. Apply the Filter
Attach the function to the appropriate filter hook within your plugin. This should be done where you handle other form field modifications, ensuring it is executed when datepicker fields are processed.
```php
add_filter('dynamic_forms/parse/field/name=my_datepicker', 'set_blocked_dates', 10, 2);
```

## Notes
The array passed to the datepickers must contain each date that is booked in the following format: `Y-m-d`