<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

# Grape Dashboard | Getting Started 

- docs soon...


REFERENCES:
- 

WALLET ADAPTER:
- currently using an older version build until the packages have been migrated to a parcel build
- Solana Wallet Adapter (https://github.com/solana-labs/wallet-adapter)

UI:
- Interface: MUI 5 https://mui.com

CREATE YOU OWN COMPONENT TO INTEGRATE WITH THE DASHBOARD:
- Create a new folder in views > XYZ
- (refer to the template component in views > Home > Template > GrapeTemplate.tsx)
- Add the component to views > Home > Home.tsx
- Note that Home.tsx has conditional loading, call the new component in the function: BasicComponent

TODO:
- Add additional farming
- Add socean integration

BUILD:
```
yarn install
yarn run build
yarn start
```