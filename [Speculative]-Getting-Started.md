> I don't know how you found this repo, but there's not really a working project here yet. I'm just trying to sketch ideas about how this might work.

# 1. Install the library

...

# 2. Create your first component

You came here because you want some components. But rather than give you a box of components that _we_ think are important, we give you the tools to build your own with well-defined, consistent behaviors. You can build components into your project as you require them, and invent new ones we haven't thought of.

To start, let's make a button. You probably need that.

Create a directory where your micro-component-library will live, and add a module to put the button in. We recommend grouping related components together in a single module since their definitions will probably be pretty small.

`components/controls.tsx`
```tsx
import React, { FC } from 'react';
import { useButton, ButtonConfig } from 'helium';

export const Button: FC<ButtonConfig> = props =>
	<button {...useButton(props)} />;
```

Great, that's a button. But if you go render it now, you'll see something odd: it just looks like a bit of plain text. There's no styling at all... not even browser defaults.

We take minimalism seriously, but not that seriously. There's actually one more thing we have to do, which is define our branding for the project.

## Define your branding

Somewhere near the very top of your React tree, add our `BrandProvider` component.

```tsx
import { BrandProvider, BrandTheme } from 'helium';

const brand: BrandTheme = {
  // todo
};

const App = () => (
  <BrandProvider brand={brand}>
    {/* the rest of your app here */}
  </BrandProvider>
);
```

You'll notice something if you're using an editor with TypeScript support: this 'brand' object has a defined shape. In fact, we're very opinionated about what constitutes an effective branded theme for a component system. If our decisions don't jive with you (or your backporting a legacy system that won't fit), see [customizing branding](#nowhere).

These colors and values represent high-level brand artifacts. They don't map one-to-one with any particular component. Each component can use them, though, to define its own look and feel. When you customize components, you can use them as well. We want to create a consistent, familiar palette of colors and sizes which you can refer to by name and use to streamline your path to consistency.