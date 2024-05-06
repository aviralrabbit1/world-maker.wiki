### Homepage
- Top squared background is taken from [ibeclick](https://bg.ibelick.com/)

## Dark Mode Theme

- Create `src/providers/theme-provider.tsx`
```js
"use client"

import * as React from "react"
import { ThemeProvider as NextThemesProvider } from "next-themes"
import { type ThemeProviderProps } from "next-themes/dist/types"

export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>
}
```
- Now, edit `src/app/layout.tsx` as -
