```mermaid
stateDiagram-v2
    state Uninitialized {
        [*] --> Uninitialized
    }
    state Initialized {
        [*] --> Initialized
    }
    state Fetching {
        [*] --> Fetching
    }
    state Resolved {
        [*] --> Resolved
        Resolved --> StatusAvailable : StatusAvailable
        Resolved --> StatusError : StatusError
        Resolved --> StatusPermanentFailure : StatusPermanentFailure
    }

    [*] --> Uninitialized
    Uninitialized --> Initialized
    Initialized --> Fetching
    Fetching --> Resolved
```