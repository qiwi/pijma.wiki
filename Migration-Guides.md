## After PR [#191](/qiwi/pijma/pull/191)

### What`s happens?

1. Remove `@qiwi/pijma-media`
2. Remove `WeakIcon`, `Icon`, `IconWrapper` and `*Icon`
3. Create new `Icon` to `@qiwi/pijma-core`
4. Add `color` and `size` props to new `Icon`
5. Remove `question`, `filter-active`, `visa`, `mastercard`, `mir`, `pci-dss`, `mir-accept`, `visa-verified`, `mcsc` icons from `Icon`
6. Add `QuestionIcon`, `FilterIcon` (with `active` prop), `VisaIcon`, `MastercardIcon`, `MirIcon`, `PciDssIcon`, `MirAcceptIcon`, `VisaVerifiedIcon`, `McscIcon` as separated components

### What`s to do?

1. copy `IconWrapper` component from previous working relase
2. create `WeakIcon` (and `Icon`) component, render new `Icon` or fallbacks components (6) for `question`, `filter-active`, `visa`, `mastercard`, `mir`, `pci-dss`, `mir-accept`, `visa-verified`, `mcsc` icons (5)
