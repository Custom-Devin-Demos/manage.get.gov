# Domain State Diagram

This diagram documents the finite state machine (FSM) for the Domain model, showing all possible states and transitions as implemented using `django-fsm`.

## Overview

The Domain model uses a state machine to track the lifecycle of `.gov` domains from initial creation through deletion. The state field is protected by `django-fsm`, meaning state changes can only occur through the decorated transition methods, not by direct field assignment.

## Domain States

The Domain model has 5 possible states defined in `src/registrar/models/domain.py:147-164`:

### 1. UNKNOWN (Default)
The domain has been created locally in the database but has not yet been accessed by the user. This is the initial state when a domain is approved from a DomainRequest.

**Key Characteristics:**
- Domain exists in local database only
- Not yet created in the EPP registry
- Transitions to DNS_NEEDED automatically on first property access (lazy creation)

### 2. DNS_NEEDED
The domain exists in the EPP registry but lacks sufficient nameservers (< 2) for DNS resolution.

**Key Characteristics:**
- Domain has been created in EPP registry via `CreateDomain` command
- Has default contacts (registrant, security, technical, administrative)
- Requires nameserver configuration before becoming operational

### 3. READY
The domain has 2 or more nameservers configured and is ready for use.

**Key Characteristics:**
- Domain has ≥2 nameservers
- Fully operational and can resolve in DNS
- Can be edited by domain managers

### 4. ON_HOLD
The domain is administratively paused with a clientHold status in the registry.

**Key Characteristics:**
- Domain cannot be edited (except by admins to remove hold)
- Does not resolve in DNS
- Infrastructure (websites, email) is offline
- Typically used before deletion (7-day policy waiting period)

### 5. DELETED
The domain has been permanently removed from the EPP registry.

**Key Characteristics:**
- Domain no longer exists in registry
- No longer resolves in DNS
- Cannot be restored
- Record remains in local database for audit purposes

## State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> UNKNOWN: Domain created from<br/>approved DomainRequest
    
    UNKNOWN --> DNS_NEEDED: dns_needed_from_unknown()<br/>[First property access]<br/>[< 2 nameservers]
    UNKNOWN --> READY: dns_needed_from_unknown()<br/>[First property access]<br/>[≥ 2 nameservers]
    
    DNS_NEEDED --> READY: ready()<br/>[Nameservers added: ≥2]
    READY --> DNS_NEEDED: dns_needed()<br/>[Nameservers removed: <2]
    
    READY --> ON_HOLD: place_client_hold()<br/>[Admin action]
    ON_HOLD --> READY: revert_client_hold()<br/>[Admin action]
    
    ON_HOLD --> DELETED: deletedInEpp()<br/>[Admin action after<br/>7-day policy period]
    DNS_NEEDED --> DELETED: deletedInEpp()<br/>[Admin action]
    
    note right of UNKNOWN
        Lazy Creation Trigger:
        - Accessing domain.statuses
        - Accessing domain.nameservers
        - Accessing domain.creation_date
        - Any property that calls _fetch_cache()
        
        Process:
        1. _fetch_cache() called
        2. _get_or_create_domain_in_registry()
        3. EPP CreateDomain command sent
        4. dns_needed_from_unknown() transition
        5. Default contacts added
        6. Auto-check nameserver count
    end note
    
    note right of DNS_NEEDED
        Automatic State Check:
        After resolving UNKNOWN state,
        _fix_unknown_state() checks
        nameserver count:
        - If ≥2: auto-transition to READY
        - If <2: remain in DNS_NEEDED
    end note
    
    note right of ON_HOLD
        7-Day Deletion Policy:
        - Policy-enforced waiting period
        - NOT system-enforced
        - Manual admin action required
        - Domain cannot be edited while on hold
        - DNS resolution disabled
    end note
    
    note right of DELETED
        Permanent Deletion:
        - Domain removed from EPP registry
        - All nameservers deleted
        - Non-registrant contacts deleted
        - DNSSEC data removed
        - Local DB record preserved for audit
    end note
```

## Transition Methods

All state transitions are implemented as methods decorated with `@transition` from `django-fsm`. These are the only valid ways to change the domain state.

### 1. `dns_needed_from_unknown()`
**Source:** UNKNOWN  
**Target:** DNS_NEEDED  
**Location:** `src/registrar/models/domain.py:1647`

**Purpose:** Creates the domain in the EPP registry during lazy creation.

**Process:**
1. Adds default registrant contact
2. Sends EPP `CreateDomain` command to registry
3. Adds default security, technical, and administrative contacts
4. Automatically checks nameserver count via `_fix_unknown_state()`
5. May auto-transition to READY if ≥2 nameservers exist

**Trigger:** Automatically called when a property is accessed on a domain in UNKNOWN state.

### 2. `ready()`
**Source:** DNS_NEEDED or READY  
**Target:** READY  
**Location:** `src/registrar/models/domain.py:1791`

**Purpose:** Marks domain as ready for use after nameservers are configured.

**Process:**
1. Sets `first_ready` timestamp (only on first transition to READY)
2. Domain becomes fully operational

**Trigger:** Called when nameservers are added (≥2) or automatically after lazy creation if nameservers already exist.

### 3. `dns_needed()`
**Source:** READY  
**Target:** DNS_NEEDED  
**Location:** `src/registrar/models/domain.py:1810`

**Purpose:** Marks domain as needing DNS configuration after nameservers are removed.

**Process:**
1. Domain marked as not ready for use
2. Requires nameserver configuration to return to READY

**Trigger:** Called when nameservers are removed (< 2 remaining).

### 4. `place_client_hold()`
**Source:** READY or ON_HOLD  
**Target:** ON_HOLD  
**Location:** `src/registrar/models/domain.py:1719`

**Purpose:** Administratively pause a domain (typically before deletion).

**Process:**
1. Sends EPP command to add clientHold status
2. Domain stops resolving in DNS
3. Domain cannot be edited (except to remove hold)

**Trigger:** Manual admin action via Django admin interface.

### 5. `revert_client_hold()`
**Source:** READY or ON_HOLD  
**Target:** READY  
**Location:** `src/registrar/models/domain.py:1734`

**Purpose:** Remove administrative hold from a domain.

**Process:**
1. Sends EPP command to remove clientHold status
2. Domain resumes DNS resolution
3. Domain can be edited again

**Trigger:** Manual admin action via Django admin interface.

### 6. `deletedInEpp()`
**Source:** ON_HOLD or DNS_NEEDED  
**Target:** DELETED  
**Location:** `src/registrar/models/domain.py:1746`

**Purpose:** Permanently delete a domain from the EPP registry.

**Process:**
1. Removes all nameservers and deletes associated host objects
2. Deletes non-registrant contacts (admin, tech, security)
3. Removes DNSSEC data
4. Sends EPP `DeleteDomain` command
5. Sets `deleted` timestamp and clears `expiration_date`
6. Deletes related Host, HostIP, and PublicContact records from local DB

**Trigger:** Manual admin action via Django admin interface, typically after 7-day policy waiting period.

**Important:** Can only be called from ON_HOLD or DNS_NEEDED states. Domains in READY state must first be placed on hold.

## Lazy Creation Mechanism

Domains start in the UNKNOWN state when created from an approved DomainRequest. The domain is not created in the EPP registry until the user first accesses it.

### How It Works

1. **Initial State:** Domain is created in local database with `state=UNKNOWN`
2. **Property Access:** User accesses any cached property (e.g., `domain.nameservers`, `domain.statuses`)
3. **Cache Fetch:** Property getter calls `_fetch_cache()` method
4. **Registry Check:** `_get_or_create_domain_in_registry()` attempts EPP `InfoDomain` command
5. **Object Not Found:** Registry returns `OBJECT_DOES_NOT_EXIST` error
6. **Lazy Creation:** `dns_needed_from_unknown()` transition is triggered
7. **EPP Creation:** Domain is created in registry via EPP `CreateDomain` command
8. **Contacts Added:** Default registrant, security, technical, and administrative contacts are added
9. **State Check:** `_fix_unknown_state()` checks nameserver count
10. **Auto-Transition:** If ≥2 nameservers exist, automatically transitions to READY; otherwise remains in DNS_NEEDED

### Code Flow

```
domain.nameservers (property access)
  └─> _get_property("nameservers")
      └─> _fetch_cache()
          └─> _get_or_create_domain_in_registry()
              └─> registry.send(InfoDomain)
                  └─> [OBJECT_DOES_NOT_EXIST error]
                      └─> dns_needed_from_unknown()
                          └─> CreateDomain in EPP
                          └─> addAllDefaults()
                          └─> _fix_unknown_state()
                              └─> [if len(nameservers) >= 2]
                                  └─> ready()
```

### Why Lazy Creation?

This pattern defers the expensive EPP registry creation until the user actually needs to interact with the domain. It prevents creating domains in the registry that may never be used.

**Note:** This lazy creation pattern may be removed in future issue #3897, but the diagram reflects the current implementation.

## Automatic Nameserver-Based Transitions

The system automatically manages transitions between DNS_NEEDED and READY based on nameserver count.

### After Lazy Creation

When a domain transitions from UNKNOWN to DNS_NEEDED via lazy creation, the `_fix_unknown_state()` method automatically checks the nameserver count:

```python
# src/registrar/models/domain.py:2112-2114
if len(self.nameservers) >= 2 and (self.state != self.State.READY):
    self.ready()
    self.save()
```

This means:
- If the domain already has ≥2 nameservers when first accessed, it immediately transitions to READY
- If the domain has <2 nameservers, it remains in DNS_NEEDED

### During Nameserver Updates

When nameservers are added or removed via the `nameservers` setter, the application code should call the appropriate transition method:
- Adding nameservers (reaching ≥2): Call `ready()`
- Removing nameservers (dropping <2): Call `dns_needed()`

## 7-Day Deletion Waiting Period

Domains must be on hold for 7 days before deletion, per policy.

### Important Notes

- **Policy-Enforced, Not System-Enforced:** The 7-day waiting period is a policy requirement, not a technical constraint in the code
- **Manual Process:** Admins must manually verify the 7-day period has passed before calling `deletedInEpp()`
- **Tracking:** The `on_hold_date` property (calculated from audit logs) shows when the domain was placed on hold
- **Days Calculation:** The `days_on_hold` property calculates how many days the domain has been on hold

### Deletion Process

1. Admin places domain on hold: `place_client_hold()`
2. Wait 7 days (policy requirement)
3. Admin verifies 7-day period via `days_on_hold` property
4. Admin deletes domain: `deletedInEpp()`

### Code Reference

```python
# src/registrar/models/domain.py:1711-1717
@property
def days_on_hold(self):
    """Return how many days the domain has been on hold, or None if not on hold."""
    date_on_hold = self.on_hold_date
    if date_on_hold:
        return (timezone.now().date() - date_on_hold).days
    return None
```

## DNS Hosting Context

The Domain state machine is **separate and independent** from DNS hosting functionality.

### DNS Hosting Overview

DNS hosting is managed through the `DnsZone` model, which has a `zone_mode` field with three options:

1. **STANDARD** - Full DNS hosting with standard configuration
2. **CDN_ONLY** - DNS hosting optimized for CDN usage
3. **DNS_ONLY** - DNS hosting without additional services

### Key Points

- **No New States:** DNS hosting does NOT introduce new domain states
- **Separate Models:** `Domain` model handles registry state; `DnsZone` model handles DNS hosting configuration
- **Independent Operation:** A domain can be in any state (UNKNOWN, DNS_NEEDED, READY, ON_HOLD, DELETED) regardless of its DNS hosting configuration
- **Zone Mode Location:** `src/registrar/models/dns/dns_zone.py:9-12`

### Relationship

```
Domain (state: READY)
  └─> DnsZone (zone_mode: STANDARD|CDN_ONLY|DNS_ONLY)
      └─> DnsAccount
      └─> VendorDnsZone
```

The domain state machine focuses on the domain's lifecycle in the EPP registry, while DNS hosting focuses on how DNS records are served. These are orthogonal concerns.

## State Field Implementation

The `state` field uses `FSMField` from `django-fsm`:

```python
# src/registrar/models/domain.py:1297-1307
state = FSMField(
    max_length=21,
    choices=State.choices,
    default=State.UNKNOWN,
    protected=True,  # Cannot change state directly
    help_text=" ",
    verbose_name="domain state",
)
```

**Key Feature:** `protected=True` means the state field cannot be changed by direct assignment. State changes must go through the `@transition` decorated methods.

## Related Documentation

- **Django FSM Decision:** [docs/architecture/decisions/0015-use-django-fsm.md](../decisions/0015-use-django-fsm.md)
- **Domain Model:** `src/registrar/models/domain.py`
- **DNS Zone Model:** `src/registrar/models/dns/dns_zone.py`
- **Model Timeline:** [model_timeline.md](./model_timeline.md)

## Summary

The Domain state machine provides a robust, auditable way to track domain lifecycle:

- **5 States:** UNKNOWN → DNS_NEEDED → READY ⇄ ON_HOLD → DELETED
- **6 Transition Methods:** All state changes go through decorated methods
- **Lazy Creation:** Domains are created in EPP registry on first access
- **Automatic Transitions:** Nameserver count automatically triggers DNS_NEEDED ⇄ READY
- **Policy Enforcement:** 7-day waiting period before deletion (policy, not code)
- **DNS Hosting Separation:** DNS hosting configuration is independent of domain state

This design ensures that domain state changes are explicit, auditable, and follow business rules enforced by the FSM library.
