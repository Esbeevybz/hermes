# Admin Contract Testing Notes

## Test Organization

The `contracts/admin/tests/` directory contains four test modules:

### 1. `err_stab.rs` - Error Stability
- Verifies error discriminant values are stable (not changed)
- Ensures error codes are unique
- Prevents accidental error code conflicts

### 2. `auth_boundary.rs` - Authorization Boundaries
- Tests unauthorized caller rejection for all admin operations
- Covers read-only entrypoint availability
- Validates basic error cases without deep state verification

### 3. `admin_lifecycle.rs` - Lifecycle Tests
- Full workflow from initialization through ownership transfer
- Tests reinitialization rejection
- Validates old admin loses permissions after transfer
- Tests self-transfer rejection

### 4. `ownership_transfer_rollback.rs` - **NEW** Comprehensive Rollback Testing
- 15 focused tests covering success, boundary, and failure paths
- **State Rollback Verification**: Each failure test confirms no partial state changes
- **Atomicity Testing**: Verifies state changes commit completely or not at all
- **Boundary Conditions**: One-second-early tests, exact timelock testing
- **Error Coverage**: All relevant error variants tested

## Test Patterns Used

### Setup Helper
```rust
fn setup(env: &Env) -> (AdminContractClient<'_>, Address) {
    env.mock_all_auths();
    let contract_id = env.register(AdminContract, ());
    let client = AdminContractClient::new(env, &contract_id);
    let admin = Address::generate(env);
    client.initialize(&admin);
    (client, admin)
}
```

### Assertion Patterns
- `assert_eq!(result, Ok(Ok(())), "clear message")` - Success assertions with descriptions
- `assert_eq!(result, Err(Ok(ContractError::X)))` - Error variant verification
- `assert!(condition, "state check message")` - State verification

### Time Manipulation
```rust
env.ledger().with_mut(|ledger| {
    ledger.timestamp = pending.accept_after;
});
```

## Running Tests

### All admin tests
```bash
cd contracts/admin
cargo test
```

### Specific test module
```bash
cargo test --test ownership_transfer_rollback
```

### Single test
```bash
cargo test --test ownership_transfer_rollback ownership_transfer_success_path -- --nocapture
```

### With output
```bash
cargo test -- --nocapture --test-threads=1
```

## Coverage Summary

| Category | Count | Examples |
|----------|-------|----------|
| Success Paths | 1 | Full proposal-to-acceptance flow |
| Failure Paths | 8 | Unauthorized, missing proposal, etc. |
| Boundary Tests | 4 | Exact timelock, one-second-early, multiple proposals |
| Rollback Tests | 6 | State unchanged after failures |

## Key Testing Principles

1. **Atomicity**: State either fully commits or fully rolls back; no partial updates
2. **Authorization**: Every mutating operation checks admin permission
3. **Timelock**: Accepts must respect the OWNERSHIP_TRANSFER_TIMELOCK_SECONDS delay
4. **Idempotence**: Calling the same operation twice with same inputs should have same effect
5. **Error Clarity**: Each error variant maps to a specific invalid condition

## State to Verify on Failure

After any failed operation, verify:
- Current admin: `client.admin()` unchanged
- Pending ownership: `client.pending_ownership()` is correct
- Cooldown: `client.get_admin_cooldown()` unchanged
- No side effects on unrelated state

## Integration Points

The admin contract is used by other contracts for:
- Authorization via `check_admin_cooldown`
- Access control decisions based on `admin()` entrypoint
- Coordinated admin transitions for multi-contract systems

Changes to ownership transfer must not affect these integration points.
