## Overview

This PR implements the logistics-router smart contract, enabling decentralized routing and orchestration for privacy-preserving logistics operations.

## Changes

### Smart Contract Implementation

**logistics-router.clar** (314 lines)
- Complete routing and shipment management system
- Provider registration and authorization
- Route creation with capacity management
- Shipment lifecycle tracking
- Settlement and rating mechanisms

### Key Features

1. **Provider Management**
   - Self-service provider registration
   - Authorization and revocation controls
   - Rating system for quality tracking

2. **Route Orchestration**
   - Create routes with origin/destination
   - Capacity management and tracking
   - Active/inactive status control
   - Base cost and duration estimation

3. **Shipment Lifecycle**
   - Create shipments on available routes
   - Status updates (pending, in-transit, delivered, cancelled)
   - Automatic timestamp tracking
   - Settlement logic for delivered shipments

4. **Rating & Reputation**
   - Provider rating system (1-5 stars)
   - Aggregate rating tracking
   - Rating count for transparency

### Contract Functions

**Public Functions:**
- `register-provider` - Self-registration for logistics providers
- `revoke-provider` - Admin revocation of provider access
- `create-route` - Define new logistics routes
- `update-route-status` - Enable/disable routes
- `update-route-capacity` - Adjust route capacity
- `create-shipment` - Create shipment on route
- `update-shipment-status` - Update shipment progress
- `settle-shipment` - Finalize delivered shipments
- `rate-provider` - Submit provider rating
- `set-platform-fee` - Configure platform fees
- `transfer-admin` - Transfer admin rights

**Read-Only Functions:**
- `is-authorized-provider` - Check provider authorization
- `get-shipment` - Retrieve shipment details
- `get-route` - Get route information
- `get-provider-shipments` - List provider's shipments
- `get-sender-shipments` - List sender's shipments
- `get-route-shipments` - Get all shipments on route
- `get-provider-rating` - Get provider rating stats
- `get-shipment-count` - Total shipments created
- `get-route-count` - Total routes created
- `get-admin` - Current admin principal
- `get-platform-fee` - Current platform fee percentage

## Technical Details

- **Language:** Clarity
- **Contract Size:** 314 lines
- **Error Codes:** 9 distinct error types
- **Status Types:** 4 shipment status states
- **Data Maps:** 8 core data structures
- **Capacity:** 100 shipments per provider/sender, 50 per route

## Security

- Provider authorization required for route creation
- Access control on shipment status updates
- Settlement locks prevent double-spending
- Platform fee capped at 10%

## Testing

Contract passes `clarinet check` with standard warnings for production readiness.

## Configuration

Updated `Clarinet.toml` with logistics-router contract configuration.
