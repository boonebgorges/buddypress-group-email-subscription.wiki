### Known Issues

##### (1) `ALTERNATE_WP_CRON` does not work properly

If you are using `ALTERNATE_WP_CRON` in wp-config.php, digests in BP Group Email Subscription will not work properly due to a WordPress core bug.

You can patch WordPress temporarily until WordPress address the problem.

See:
https://core.trac.wordpress.org/attachment/ticket/24160/24160.01.patch

Original bug report:
https://wordpress.org/support/topic/digests-containing-empty-content-when-running-alternate_wp_cron

--

#### (2) Can I send emails in batches?

If your host imposes a limit on the number of emails you can send, you might want the ability to throttle or send emails in batches.

One user has [confirmed](https://github.com/boonebgorges/buddypress-group-email-subscription/issues/36#issuecomment-12685662) that the [Mail Queues](https://wordpress.org/extend/plugins/mail-queues/) plugin works for them.