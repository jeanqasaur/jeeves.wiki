# Jelf Overview
Jelf is a web framework that extends the Jeeves execution model across the application and database layers.

# Using Jelf
To use Jelf, you will need these dependencies. While `macropy` is required to run Jeeves at all, the other two are specific to Jelf.

```
pip install macropy`
pip install django`
pip install Jinja2`
```

Note that Jelf should be considered *completely experimental* at this point. You can find a skeleton in `demo/jelf-skeleton`.

## Jelf Models

You can make a model in `jelf/models.py` and declare policies like this:

```python
class UserProfile(Model):
    username = CharField(max_length=1024)
    email = CharField(max_length=1024)

    level = CharField(max_length=6,
                    choices=(('normal', 'normal'),
                        ('pc', 'pc'),
                        ('chair', 'chair')))

    # Declares the public value that should be shown
    # when the e-mail cannot be. In this case, just show
    # "" when the e-mail cannot be shown.
    @staticmethod
    def jeeves_get_private_email(user):
        return ""

    # Declare the policy for when the e-mail can be shown.
    # In this case, you can only see the e-mail if you are the
    # chair of the user in question.
    @staticmethod
    @label_for('email')
    @jeeves
    def jeeves_restrict_userprofilelabel(user, ctxt):
        return user == ctxt or (ctxt != None and ctxt.level == 'chair')
```

## Jelf Application Code and Views

Application code goes in `jelf/views.py`. See the comments and examples in the skeleton.