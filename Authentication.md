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

## In `src/app/layout.tsx`,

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