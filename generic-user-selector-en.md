# Generic User Selector

hamail allows you to retrieve user lists filtered by custom conditions.

- Authors of posts with specific tags
- Users who commented on specific posts

![Screenshot 2024-11-25 15 02 48](https://github.com/user-attachments/assets/51a85fdb-d189-4920-bbf6-e35660dd4f58)

*[日本語版はこちら](ジェネリックユーザーセレクター.md)*

## Prerequisites

Let's create a feature to send notifications to users using the following example:

1. A custom post type `event` exists.
2. Logged-in users can participate in these events. For example, when a user presses the "Participate" button for an event with post ID 10, `participating = 10` is saved in `wp_usermeta`.

In this case, let's assume we can retrieve participants using WP_User_Query as follows:

```php
$query = new WP_User_Query( [
    'role' => 'subscriber',
    'meta_query' => [
        [
            'key' => 'participating',
            'value' => $event_id,
        ],
    ],
] );
```

## Basic Flow

1. First, add a UI for searching events using a filter hook.
2. Use the registered hook to enable JavaScript to "search using the search API & return a list of users when selected".
3. Prepare an endpoint by extending the REST API class.

## Register a Filter Hook

Register a filter hook to add the UI:

```php
add_filter( 'hamail_generic_user_group', function( $groups ) {
    $groups[] = [
         'id'       => 'hamail_event_participants',
         'label'    => __( 'Event Participants', 'my-plugin' ),
         'endpoint' => 'hamail/v1/search/event-participants',
    ];
    return $groups;
} );
```

This will generate a new radio button in the "User Search" section.

## Extend the REST API Class

Next, extend `Hametuha\Hamail\Pattern\RecipientSelector` to create a REST API.
Refer to [tests/app/Hametuha/HamailDev/Groups/TagAuthor.php](https://github.com/hametuha/hamail/blob/master/tests/app/Hametuha/HamailDev/Groups/TagAuthor.php) as an example.

```php
class MyEventParticipantsApi extends Hametuha\Hamail\Pattern\RecipientSelector {



}
```

Once completed, instantiate this class.
