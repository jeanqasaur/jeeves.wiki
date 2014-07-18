While developing the HIPAA test case, I've found several practices to avoid and patterns to favor:

* Do not import django.db.models.Model. Import jeevesdb.JeevesModel.JeevesModel instead. This will allow your Jeeves policies to work, and to easily tell when you have inherited your models from the wrong class.

* Raising exceptions from within a facet does not work. This is relevant in the django pattern:

 `if x==None:
    raise Http404`

 In a view, this will not work if x is a faceted value.

* When objects compose others, there can be two ways to implement policies: putting the policy on the container object, or the contained object. These two possible implementations might seem to have the same executions at some times. The decision on which to choose should be selected based on what the sense of the policies are:

 1. If a company has-a CEO, who has-an SSN, then the policy protecting the SSN should be on the CEO (e.g. 1 level up), as the CEO wants to protect their privacy, not the company.

 2. If a company has-a customer who has-a first name, then the policy protecting the first name should be on the company (e.g. 2 levels up), as the company (may) want to protect the name of their customers. A customer only cares about the access to their name when their data is connected to a company purchase, and so the policy should be at that level.

 While this does not cover all object systems, it should be a guide as to how to think about implementing policies.

* When creating a public value to return from jeeves_get_private_*, remember to save the public value to return (if it's a model). The returned object will create a faceted value of the containing object with a reference to the new contained object, and this reference can only be created if the object to refer to already exists.

* Remember to wrap your view in the request_wrapper, and to have your view return a tuple<template, templateData>. The request_wrapper figures out which values to display based on your policies. It seems that eventually, this will be built into the codeset, and request_wrapper will not be needed.

* While I'm still not always clear when the right time to call concretize is in the templates, concretize values that are facted, preferably as late as possible.