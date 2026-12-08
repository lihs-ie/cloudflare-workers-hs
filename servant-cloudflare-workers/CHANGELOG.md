# Changelog

## Unreleased

- Require `servant-0.20.4` and follow its `application/json` media type.
- Support typed multi-status server responses through Servant `UVerb`,
  `WithStatus`, typed `Headers`, and the public `respond` helper.
- Add NamedRoutes support and Workers-specific edge combinators.
- Split unit and conformance tests by responsibility.
