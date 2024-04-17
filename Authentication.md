## To use Clerk and NextJS with bun, add sdk to the project
```sh
bun add @clerk/nextjs @clerk/themes
```
In `.env`, 
```
NEXT_PUBLIC_URL=http://localhost:3000/
NEXT_PUBLIC_DOMAIN=localhost:3000
NEXT_PUBLIC_SCHEME=http://
```

## Modify `src/app/layout.tsx`,

<table>
<tr>
<td> Before</td> <td> After</td>
</tr>
<tr>
<td> 


```js
export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
      <html lang="en">
        <body className={inter.className}>{children}</body>
      </html>
  );
}
```

</td>
<td>


```js
import { ClerkProvider } from "@clerk/nextjs";

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <ClerkProvider>
      <html lang="en">
        <body className={inter.className}>{children}</body>
      </html>
    </ClerkProvider>
  );
}
```


</td>
</tr>
</table>

## Create `src/middleware.ts`
```ts
import { authMiddleware } from "@clerk/nextjs";

export default authMiddleware({
  // Allow signed out users to access the specified routes:
  publicRoutes: ['/site', '/api/uploadthing'],
});
 
export const config = {
  matcher: [
    // Exclude files with a "." followed by an extension, which are typically static files.
    // Exclude files in the _next directory, which are Next.js internals.
    "/((?!.+\\.[\\w]+$|_next).*)",
    // Re-include any files in the api or trpc folders that might have an extension
    "/(api|trpc)(.*)"
  ]
};

```

## Create sign-in and sign-up pages

<table>
<tr>
<td> src/app/(main)/agency/(auth)/sign-in/[ [...sign-in]]/page.tsx </td> <td> src/app/(main)/agency/(auth)/sign-up/[ [...sign-up]]/page.tsx </td>
</tr>
<tr>
<td> 


```js
import { SignIn } from '@clerk/nextjs'
import React from 'react'

const page = () => {
  return (
    <SignIn />
  )
}

export default page
```

</td>
<td>


```js
import { SignUp } from '@clerk/nextjs'
import React from 'react'

const page = () => {
  return (
    <SignUp />
  )
}

export default page
```


</td>
</tr>
</table>

### Center the authentication component in `src/app/(main)/agency/(auth)/layout.tsx`

```js
import React from 'react'
const AuthLayout = ({ children }: { children: React.ReactNode}) => {
  return (
    <div className='h-screen flex items-center justify-center'>{children} </div>
  )
}
export default AuthLayout
```
