# Title
How Pick and Omit Keep Your TypeScript Code DRY

## Introduction
When we build a big project in TypeScript, we create many interfaces to define our data. Sometimes we end up writing the same properties again and again in different places. This make our code messy and hard to maintain. In this blog, I will discuss how Pick and Omit utility types prevent code duplication and help us follow the DRY (Don't Repeat Yourself) principle.

## Main Discussion

In real-world projects, we often have a master interface like User that hold everything—id, name, email, password, and role. However, different parts of the app only need certain parts of that data. For instance, a login form doesn't needs id or role, and a public profile card should never expose password. Without utility types, developers end up rewriting the same fields again and again in separate interfaces, which create duplicate code. Pick and Omit solve this by letting you create specialized "slices" directly from the master interface. With Pick, you select only the properties you want to keep, while with Omit, you remove the properties you want to hide. This keep your code DRY (Don't Repeat Yourself) because the master interface remain the single source of truth—whenever you update a field in the master interface, every picked or omitted type stay automatically in sync.

interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
}

// Pick: Select only the fields you need
type UserPreview = Pick<User, "id" | "name">;

// Omit: Remove the fields you don't want
type CreateUserInput = Omit<User, "id">;

const preview: UserPreview = { id: 1, name: "Rahim" };
const newUser: CreateUserInput = {
  name: "Karim",
  email: "karim@example.com",
  password: "secret",
  role: "user",
};

## Conclusion

Using Pick and Omit is a very smart habit for any TypeScript developer. It save your time, reduce duplicate interfaces, and keep your codebase clean and DRY. Next time you need a smaller version of an existing interface, don't copy-paste the fields—just use Pick or Omit.
