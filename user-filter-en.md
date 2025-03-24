# User Filter

User filters allow you to apply filters to a single WP_User_Query. A key feature is the ability to stack multiple filters.
For an example, see [tests/app/Hametuha/HamailDev/Filters/GmailUsers.php](https://github.com/hametuha/hamail/blob/master/tests/app/Hametuha/HamailDev/Filters/GmailUsers.php), which filters by email address.

*[日本語版はこちら](ユーザーフィルター.md)*

## Overview of User Filters

User filters are a feature that allows stacking multiple filter conditions on WordPress's `WP_User_Query`. This enables combining complex user search conditions. Filters operate independently, each modifying the arguments of `WP_User_Query` to ultimately retrieve the desired set of users.

## Main Components

The user filter functionality consists of the following main components:

1. **UserFilterPattern** - An abstract base class for all user filters
   - Provides basic filter functionality
   - Handles registration with WordPress hooks
   - Provides basic UI rendering functionality

2. **UserFilterInputPattern** - An extension class for text input-based filters
   - Provides input fields for text, date, email, etc.
   - Extends `UserFilterPattern`

3. **UserFilterWithValidatorInterface** - An interface for filters with validation functionality
   - Provides input validation functionality

## Types of Filters

User filters come in the following types:

- **Checkbox type** - Filters that allow multiple selections (default)
- **Radio button type** - Filters that allow a single selection
- **Text input type** - Free input filters (text, date, email, URL, etc.)

## How to Implement User Filters

To implement a user filter, follow these steps:

1. Create a class that extends `UserFilterPattern` or `UserFilterInputPattern`.
2. Implement the following required methods:
   - `id()` - Returns a unique identifier for the filter
   - `description()` - Returns a description (label) for the filter
   - `options()` - Returns filter options (key-value pairs)
   - `convert_users()` - Implements logic to modify `WP_User_Query` arguments

3. Override the following methods as needed:
   - `type()` - Specifies the filter type (default is 'checkbox')
   - `help_text()` - Provides help text for the filter
   - `render()` - Implements custom UI if needed

4. If validation is needed, implement `UserFilterWithValidatorInterface` and add the `validate_callback()` method.

### Basic Implementation Example

Here's an example of filtering by email domain (`GmailUsers.php`):

```php
<?php
namespace Hametuha\HamailDev\Filters;

use Hametuha\Hamail\Pattern\Filters\UserFilterPattern;

class GmailUsers extends UserFilterPattern {
    // Specify radio button type
    protected function type() {
        return 'radio';
    }

    // Filter description
    public function description(): string {
        return 'Mail Hosting';
    }

    // Filter ID
    public function id(): string {
        return 'gmail';
    }

    // Filter options
    public function options(): array {
        return [
            ''        => 'Do not filter',
            'gmail'   => 'Gmail',
            'yahoo'   => 'Yahoo',
            'hotmail' => 'Hotmail',
            'example' => 'Example',
        ];
    }

    // Modify WP_User_Query arguments
    protected function convert_users( $args, $values = [], $original_args = [] ) {
        foreach ( $values as $value ) {
            if ( $value ) {
                $args[ 'search_columns' ] = [ 'user_email' ];
                foreach ( $values as $value ) {
                    $args[ 'search' ] = '*@' . $value . '*';
                }
            }
        }
        return $args;
    }
}
```

### Example Using Input Fields

Here's an example of filtering by registration date (`RegisteredUsers.php`):

```php
<?php
namespace Hametuha\HamailDev\Filters;

use Hametuha\Hamail\Pattern\Filters\UserFilterInputPattern;

class RegisteredUsers extends UserFilterInputPattern {
    // Specify date input type
    protected function type() {
        return 'date';
    }

    // Filter ID
    public function id(): string {
        return 'registered-date';
    }

    // Filter description
    public function description(): string {
        return 'Registered Since';
    }

    // Help text
    protected function help_text() {
        return 'Filter users registered since specified date.';
    }

    // Modify WP_User_Query arguments
    protected function convert_users( $args, $values = [], $original_args = [] ) {
        if ( ! empty( $values ) ) {
            foreach ( $values as $value ) {
                if ( empty( $value ) ) {
                    continue;
                }
                if ( ! isset( $args['date_query'] ) ) {
                    $args['date_query'] = [];
                }
                $args['date_query'][] = [
                    'column'    => 'user_registered',
                    'after'     => $value,
                    'inclusive' => true,
                ];
            }
        }
        return $args;
    }

    // Validation
    public function validate_callback( $values, \WP_REST_Request $request ) {
        $error = false;
        foreach ( $values as $value ) {
            if ( '' === $value || preg_match( '/^\d{4}-\d{2}-\d{2}$/', $value ) ) {
                continue;
            }
            $error = true;
        }
        return ! $error;
    }
}
```

## How Filters Work

User filters work as follows:

1. They are registered with WordPress hooks in the `init()` method of the `UserFilterPattern` class:
   - `hamail_user_filters` - Filter registration
   - `hamail_user_args` - Query argument modification
   - `hamail_user_filter_validate_callback` - Validation callback registration
   - `hamail_user_filter_rendering` - UI rendering

2. The `UserFilter` helper class registers a REST API endpoint and applies the filters.

3. When a filter is applied, the `convert_users()` method of each filter is called, modifying the arguments of `WP_User_Query`.

4. When multiple filters are applied, each filter is applied in sequence, generating the final query arguments.

## Implementation Notes

- Filter IDs must be unique.
- In the `convert_users()` method, respect existing arguments while adding new conditions.
- Since filters can be stacked, consider compatibility with other filters.
- If validation is needed, implement `UserFilterWithValidatorInterface` and provide appropriate validation logic.

## Advanced Usage Examples

### Combining Multiple Filters

By combining multiple filters, you can create more complex user queries. For example, you can search for users who:

- Have specific roles,
- Registered after a specific date, and
- Use specific email domains

### Implementing Custom UI

You can implement custom UI by overriding the `render()` method. For example, you can add advanced UI components like sliders or calendar pickers.

### Filtering by Metadata

To filter by user metadata, use `meta_query` in the `convert_users()` method:

```php
protected function convert_users( $args, $values = [], $original_args = [] ) {
    if ( ! empty( $values ) ) {
        if ( ! isset( $args['meta_query'] ) ) {
            $args['meta_query'] = [];
        }
        $args['meta_query'][] = [
            'key'     => 'your_meta_key',
            'value'   => $values,
            'compare' => 'IN',
        ];
    }
    return $args;
}
```

## Summary

User filters are a powerful feature that extends WordPress's `WP_User_Query` to enable complex user searches. When properly implemented, they provide a flexible interface for searching and selecting users.
