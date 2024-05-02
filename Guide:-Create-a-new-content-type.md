
### Drupal setup needed

1. Create a new content type, add the fields. In this case we have called the content type "Test content" and we will have the body field, and a textfield called Testfield: 
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/95fe3819-548d-4d6e-a7fb-43f22e2993f3)
2. In order to use the preview functionality, you have to add it to the next-drupal setup: 
   * go to https://next-drupal-starterkit.lndo.site/en/admin/config/services/next/entity-types
   * add a new entity, select your content type
   * configure it like this: 
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/3e22ac21-2447-473a-8b3f-8359daf1e840)

![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/5f65ebb5-a094-44d3-ab0d-59c593464f04)
3. configure the graphql_compose schema for the new content type, configure as follows: (note that we are enabling all checkboxes)
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/e41f5fc3-5af2-4201-b69d-9d307192e825)

4. Create a node of your new content type:

![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/46781278-061a-44bd-970e-0d677abb1a05)


> We cannot commit the configuration changes here, but I have included the database used in my tests:
[db_with_content_type.gz](https://github.com/vermario/next-drupal-starterkit/files/15173843/db_with_content_type.gz)

### Frontend setup needed

1. run `lando npm run grapqhl-codegen` to update the type definitions, now that we have a new content type.

2. apply the code changes in this PR, I will add comments on the code.