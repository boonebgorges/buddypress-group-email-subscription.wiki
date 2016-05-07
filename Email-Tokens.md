BuddyPress 2.5 introduced native emails, which includes a [Tokens](https://codex.buddypress.org/emails/email-tokens/) system.

For GES 3.7.0, we are adding support for BuddyPress 2.5 and with that, some custom tokens of our own:

- `{{ges.action}}` - The activity action used by GES. Includes HTML. eg. `[Ray] started the topic [Awesome] in the forum [Awesome]`.
- `{{ges.subject}}` - The subject line used by GES.  This is basically the same as `{{ges.action}}`, but without HTML tags.
- `{{ges.settings-link}}` - Link to change the group email settings for the recipient.
- `{{ges.email-setting-description}}` - Descriptive text for the user's current group description. eg. `Your email setting for this group is: All Email.`
- `{{ges.email-setting-links}}` - Group setting and unsubscribe links with descriptive text. Used in plain-text emails. eg. `To change your email setting for this group, please log in and go to: LINK`.
- `{{ges.unsubscribe}}` - Group unsubscribe link for the recipient.
- `{{ges.unsubscribe-global}}` - Global unsubscribe link for the recipient.  Will unsubscribe the user from all groups.  Only takes effect if the `Global Unsubscribe link` option is enabled on the WP admin dashboard's `Group Email Options` page.
- `{{usermessage}}` - The content being posted.
- `{{thread.url}}` - Link to the item being posted.

The following tokens are un-used in the default email content:
- `{{poster.url}}` - Link to the poster's profile page.
- `{{poster.name}}` - Display name of the poster.
- `{{recipient.id}}` - The recipient's user ID.
- `{{group.id}}` - The group ID.