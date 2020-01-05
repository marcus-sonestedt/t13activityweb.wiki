# Welcome to the t13activityweb wiki!

## Backlog / Notepad

Things to think about for the future

### User interface issues

* Split 'my activities' / 'upcoming events' into two pages
* Add a way to show events 101-200 and beyound (currently showing first 100 from today)
* FAQ styling needs some love

### Performance issues

* Task assigned/total counts seem to take a bit of time on sqlite on the live site. Maybe not necessary, or it could be cached if we figure out how to invalidate such caches in a controlled manner. Might need to add a service layer on top of models, or extend its manager (i.e. the objects) object somehow.
