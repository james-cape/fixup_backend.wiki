To deploy 'hello world' app to heroku:

Ensured runtime.txt has `python-3.7.1` (One of the approved Python versions for Heroku)

Followed Terminal [instructions link](http://whitenoise.evans.io/en/stable/changelog.html#v4-0) to update Whitenoise.

Disabled collect status: `heroku config:set DISABLE_COLLECTSTATIC=1`