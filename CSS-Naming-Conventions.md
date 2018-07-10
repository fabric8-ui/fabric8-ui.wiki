Whenever we have unobfuscated CSS rules contributed by multiple independent components, there is a chance that rules will collide resulting in unintended behavior. To avoid collisions, we follow BEM notation for `block`s and `element`s. Additionally, a `domain` prefix ensures rules are unique whenever we import third party libraries that also follow BEM notation. This is the same concept as [reverse-DNS](https://en.wikipedia.org/wiki/Reverse_domain_name_notation).

`{domain}-{block}__{element}.is-{modifier}`

Domains must be globally unique. Base the name on the component repository / codename. Example domains:

* `f8-analytics`
* `f8-planner`
* `f8-ui`

When using SCSS or LESS, use the parent selector to simplify rule creation.

```scss
// Good
.f8-planner-list {

  &__item {
    &.is-modifier {
      ...
    }
    ...
  }

  &.is-modifier {
    ...
  }
}

// Bad
.f8-planner-list {
  ...
}

.f8-planner-list--modifier {
  ...
}

.f8-planner-list__item {
  ...
}

.f8-planner-list__item--modifier {
  ...
}
```

### Modifiers

BEM uses fully qualified modifiers while PatternFly does not, but instead opts for a shorter syntax: `pf-m-{modifier}`. We will follow PatternFly and use modifiers in the form of `.is-{modifier}`. We can do this because:

* Modifiers should only ever be applied to elements with a `block` or `element` class name and never on tags. eg. `.f8-planner-list.is-expanded`
* We should not be overriding styles of other components from within a parent component. If a component wants to allow for different variants, then the component should supply API through input props accordingly. Consider the CSS of a component to be private.
* Modifiers will typically only be used when creating generic reusable UI components. Not for layouts.
* The brevity of the shorter syntax makes debugging class styles in web inspector easier.

```scss
// Good
.f8-planner-list {
  &.is-expanded {...}

  &__item {
    &.is-active {...}
  }
}
```
```html
// Good
<ul class="f8-planner-list is-expanded">
  <li class="fa-planner-list__item is-active">...</li>
  ...
</ul>
```

```scss
// Bad
ul {
  &.is-expanded {...}

  & li {
    &.is-active {...}
  }
}
```
```html
// Bad
<ul class="is-expanded">
  <li class="is-active">...</li>
  ...
</ul>
```

### View Encapsulation / CSS Modules

View encapsulation (Angular) and CSS modules (React) both scope CSS rules to their component owner. This ensures that CSS rules will never collide across components. It also enforces that parent components should not attempt to override the CSS of child components. In certain circumstances it may be necessary to override third-party UI component CSS in which case exceptions can be made.

Since rules are scoped to the component we can omit the `domain` from the CSS selector as follows:

`{block}__{element}.is-{modifier}`

The similar syntax provides consistency and understanding across all our CSS.

### References
* [PatternFly Guidelines](http://www.patternfly.org/patternfly-next/guidelines/)
* [UXD Guidelines](https://uxd.fabric8.io/code-guidelines/)