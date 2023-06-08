## Meeting

- Every one brings to the meeting common technical decisions (DHIS2, React, TS, ...) that impact all the teams.
- Technical proposals, showing some code.
- Use EyeSeeTea/dhis2-app-skeleton as demo repository?
- Some features may be incremental.
- Coding dojo -> in addition to the training sessions, add more docs, discussion.
- Vite: creat-react-app alternative, migrate skeleton-app -> new projects.
- Tools that can be useful in CI process (tests, increase of build zip, ...)
- Tests: at least complex logic entity.
- Jorge: react/testing-library, mockito. mock data layer -> https://github.com/EyeSeeTea/uhcpw

- https://github.com/tokland/vite-react-playground
    - playwright (alternative to cypress) -> Incremental
    - type-route (alternative to react-router-dom)
    - zustand (global state manager) -> Incremental
    - Custom Lodash (Collection, HashMap, ...) -> Incremental
    - CancelableAsync -> Future (called Async). map, flatMap, sequential
    - ...

## Meeting (08/06/2023)

- [Arnau] Bundle size:

    - Analyze current bundle size:
        - yarn add -D source-map-explorer
        - GENERATE_SOURCEMAP=true yarn build
        - Add script to package.json: "analyze": "source-map-explorer 'build/static/js/*.js'",
        - yarn analyze

    - Github action for diff size: https://github.com/marketplace/actions/bundle-size-diff

- [Sneha]:
    - Glass: Top-down/bottom-up approach for Glass
    - Glass: program rules engine. How to test? Separate to NPM package?
