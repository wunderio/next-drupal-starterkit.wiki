This guide shows the steps needed to add a new content type to Drupal, and render its content in the frontend.

### Setting up the content type in Drupal

1. **Create a new content type,** add the fields. In this case we have called the content type "Test content" and we will have the body field, and a textfield called Testfield: 
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/95fe3819-548d-4d6e-a7fb-43f22e2993f3)
2. In order to use the preview functionality, you have to **add the new content type to the next-drupal setup**: 
   * go to https://next-drupal-starterkit.lndo.site/en/admin/config/services/next/entity-types
   * add a new entity, select your content type
   * configure it like this: 
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/3e22ac21-2447-473a-8b3f-8359daf1e840)

![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/5f65ebb5-a094-44d3-ab0d-59c593464f04)
3. configure the **graphql_compose schema for the new content type**, configure as follows: (note that we are enabling all checkboxes)
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/e41f5fc3-5af2-4201-b69d-9d307192e825)

4. Add a test node of your new content type:
![image](https://github.com/vermario/next-drupal-starterkit/assets/185412/46781278-061a-44bd-970e-0d677abb1a05)

### Frontend changes needed

1. Since we have modified the graphql schema, we now need to run `lando npm run grapqhl-codegen` to update the type definitions
2. Edit `next/lib/graphql/fragments/nodes.ts` and add a new fragment for this node type:
```typescript
export const FRAGMENT_NODE_TESTCONTENT = graphql(`
  fragment FragmentNodeTestcontent on NodeTestContent {
    body {
      ...FragmentTextSummary
    }
    testfield
  }
`);
```

then, add this fragment to the existing `FragmentNodeUnion` fragment, together with the other existing fragments:

```typescript
export const FRAGMENT_NODE_UNION = graphql(`
  fragment FragmentNodeUnion on NodeInterface {
    [...]
    ...FragmentNodeArticle
    ...FragmentNodeFrontpage
    ...FragmentNodePage
    ...FragmentNodeTestcontent // <- Our new fragment
```


3. Now, we will need to create a type for the new content type, by adding this to `next/types/graphql.ts`:
```typescript

/**
 * From TypedRouteEntity, create a type for Test Content data
 */
export type TestContentType = Extract<
  TypedRouteEntity,
  { __typename: "NodeTestContent" }
>;

```
4. Add a new component, by creating a file: `next/components/node/node--test-content.tsx`

```
import { FormattedText } from "@/components/formatted-text";
import type { TestContentType } from "@/types/graphql";

export function NodeTestContent({
  testContent,
}: {
  testContent: TestContentType;
}) {
  return (
    <div className="grid gap-4">
      <h2>{testContent.title}</h2>
      <FormattedText html={testContent.body?.processed} />
      {testContent.testfield}
    </div>
  );
}
```
5. Modify the existing `next/components/node/node--test-content.tsx` file, adding a new case for the switch (remember to also import the new component)

```typescript
import { NodeTestContent } from "@/components/node/node--test-content";
[...]
    case "NodeTestContent": {
      return <NodeTestContent testContent={node} />;
    }

```

