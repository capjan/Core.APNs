# CoreAPNs

A simple client to emit Apple Push Notifications for testing purposes.

## Running the sandbox integration test

The test sends a real notification to a sandbox device. To build without sending one, use `swift build`.

1. Copy `Tests/CoreAPNsTests/TestConfig.example.swift` to `TestConfig.swift` in the same folder.
2. Rename the copied class from `TestConfigExample` to `TestConfig`. Set the team ID, key ID, local key path, sandbox device token, bundle ID and test payload in the copy.
3. Keep the signing key outside the repository. Never put credentials in the tracked example. Verify the destination before running `swift test --filter CoreAPNsTests.testSimpleAlert`.
