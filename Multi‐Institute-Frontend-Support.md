# Frontend Changes for Multi-Institute Support

The frontend of the life-research-members-portal has been significantly restructured to support multiple institutes seamlessly. The routing system has been updated to introduce institute-specific navigation.

## Institute-Specific Routing

Major pages are now accessed through the institute's `urlIdentifier`. For example, Life Research Institute's home page and related pages are now accessible under `/lri`.

```javascript
const PageRoutes = {
  instituteHome: (urlIdentifier: string) => `/${urlIdentifier}`,
  allMembers: (urlIdentifier: string) => `/${urlIdentifier}/members`,
  allProducts: (urlIdentifier: string) => `/${urlIdentifier}/products`,
  allEvents: (urlIdentifier: string) => `/${urlIdentifier}/events`,
  // Many other routes follow the same patterns particularly the main pages where everything appears
};
```

This new structure facilitates the management of institute-specific content and enhances user experience by providing a customized view for each institute.

## Institute Selector Dropdown

When users visit the main route, they are now greeted with an institute selector dropdown. This tool is crucial for users who are part of multiple institutes, as it allows them to select which institute's information they wish to access.

![Institute Selector](https://github.com/liferesearchapp/life-research-members-portal/assets/35835109/86fe98e3-1325-4ef9-acb6-f54c0e1cb2bc)

The dropdown is consistently accessible through the navbar, allowing users to switch between their associated institutes with ease.

The `InstituteSelector` component is responsible for allowing users to switch between institutes. This functionality is crucial for a multi-institute platform, ensuring the context of the institute remains central to the user experience.

Here's a brief explanation of how the `InstituteSelector` works:

- The component consumes the `MemberInstituteCtx` to access the list of institutes associated with the member.
- It uses the `useSelectedInstitute` hook to get and set the currently selected institute.
- Upon loading, the component checks for an institute identifier in the URL. If found, it attempts to set this as the current institute.
- If no identifier is present, or the identifier does not match any institutes, the user is redirected to the home route and prompted to select an institute.
- When a user selects an institute from the dropdown, the component updates the current institute context and navigates to the corresponding institute-specific page.

## Implementation of InstituteGuard

To ensure the correct institute context is always in use, we have implemented a feature called `InstituteGuard`. This is a safeguard that sits on top of our entire application. It verifies that an institute is selected at all times during user interaction with the portal. If a user has not selected an institute, `InstituteGuard` intervenes by presenting a dropdown for institute selection.

The guard is implemented such that no matter where the user navigates within the app, they will be within the context of a selected institute. If this context is lost or not yet established, the dropdown appears, prompting the user to select an institute before proceeding.

With `InstituteGuard`, we ensure a consistent and user-specific experience, as all content and navigation are dynamically adjusted based on the selected institute. This approach greatly simplifies the user interface and reduces the risk of users interacting with content from the wrong institute context.

<img width="523" alt="Screenshot 2024-04-18 at 6 40 11 PM" src="https://github.com/liferesearchapp/life-research-members-portal/assets/35835109/fa333cba-eeb9-49c2-a48e-4ce49b99ae7a">

The image above shows the code for `InstituteGuard`. As depicted, it wraps around the core components of our application, providing a reliable check-and-direct mechanism for institute context management.

## Use of `useSelectedInstitute()` hook

Following the operation of the `InstituteSelector` component and `InstituteGaurd` component, the `useSelectedInstitute` hook serves as a key element within our application's architecture. This hook taps into `SelectedInstituteCtx`, a context that provides the entire application with access to the currently selected institute.

Example in `InstituteGuard` component

<img width="590" alt="Screenshot 2024-04-18 at 6 57 08 PM" src="https://github.com/liferesearchapp/life-research-members-portal/assets/35835109/0698e9ca-92ab-4ae5-9ec1-94a731b6a537">

The context ensures that at any point within the user's session, there is a consistent understanding of which institute's data and settings should be presented, based on the institute they have selected. As users navigate through the application, the context remains updated and informs all components, thereby tailoring the user experience to the context of the selected institute.

The `useSelectedInstitute` hook makes it straightforward for any component within our application to:

- Access the information of the currently selected institute.
- Update the selected institute, which then propagates this change throughout the application.

By maintaining a central source of truth for the selected institute's state, the application can dynamically adjust content, permissions, and features, ensuring that the experience remains relevant to the user's current institute context.

## Shared Elements Across Institutes

For elements such as products that are intended to be shared among institutes, the interface now includes options to specify the institutes with which the content should be associated.

![Creating New Product](https://github.com/liferesearchapp/life-research-members-portal/assets/35835109/be0e73f6-b811-43a5-b68c-c35c33c04140)

Once the product is created, it can be further edited to change the associated institutes via an edit functionality (so when this goes lives the products which are already there no need to recreate them), providing flexibility and control over shared resources. These enhancements are to provide a seamless and intuitive user experience while accommodating the diverse and dynamic nature of multi-institute collaborations.
