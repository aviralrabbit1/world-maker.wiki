## Set up `uploadthing` environment by
- Installing the package:
  ```sh
  bun add uploadthing @uploadthing/react
  ```
- Add `.env` variables (secret)
  ```
  UPLOADTHING_SECRET=...
  ```

## Edit `tailwind.config.ts` as

<table>
<tr>
<td> Before</td> <td> After</td>
</tr>
<tr>
<td> 


```js
import type { Config } from "tailwindcss"

const config = { ... } satisfies Config

export default config
```

</td>
<td>


```js
import type { Config } from "tailwindcss"
import { withUt } from 'uploadthing/tw';

const config = withUt({ ... }) satisfies Config

export default config
```


</td>
</tr>
</table>