We need a utility repository of reusable code. Probably as a mono-repo.

List of components:

    - caching: functions / decorators
    - promiseMap (run promises sequentially)
    - match (tagged unions matcher): https://gist.github.com/tokland/c0db1473cc9bfa924470e52bdac8450c
    - Either
    - Maybe
    - Future (wrapper over Fluture): https://github.com/EyeSeeTea/d2-api/issues/50
    - Future/ApiResponse wrapping (for new/old apps)