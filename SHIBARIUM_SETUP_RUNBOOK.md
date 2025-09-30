# Shibarium Identity Stack - Issuer Node Deployment Runbook

**Complete step-by-step guide for deploying Privado ID Issuer Node on Shibarium networks**

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [Configuration Files](#configuration-files)
- [Deployment Steps](#deployment-steps)
- [Post-Deployment Setup](#post-deployment-setup)
- [Smoke Tests](#smoke-tests)
- [Troubleshooting](#troubleshooting)
- [Production Checklist](#production-checklist)

---

## Prerequisites

### Required Software
- Docker (20.10+)
- Docker Compose (2.0+)
- `make` utility
- `curl` or `wget`
- A text editor

### Required Assets
1. **Funded Private Key** with BONE tokens on target network:
   - **Puppynet (testnet)**: Request from Shibarium community/faucet
   - **Shibarium Mainnet**: Purchase BONE tokens

2. **Deployed Contracts** (see `../addresses.puppynet.json` for Puppynet addresses):
   - State Contract (GIST registry)
   - IdentityTreeStore Contract (RHS for revocation)

### System Requirements
- **RAM**: Minimum 4GB, recommended 8GB+
- **Disk**: 20GB free space
- **Network**: Stable internet connection
- **Ports**: 3001 (API), 8088 (UI), 5432 (Postgres), 6379 (Redis)

---

## Configuration Files

The following three files have been pre-configured for Shibarium:

### 1. `resolvers_settings.yaml`
Network resolver configuration defining Puppynet and Shibarium mainnet.

**Key Networks Configured:**
- `privado:main` - For Privado ID wallet compatibility
- `polygon:amoy` - For cross-chain compatibility
- `shibarium:testnet` - Puppynet (Chain ID: 157)
- `shibarium:main` - Shibarium Mainnet (Chain ID: 109)

### 2. `.env-issuer`
Main issuer node environment configuration.

**Key Settings:**
- API server URL and port
- Database and Redis URLs
- KMS configuration (localstorage)
- Network resolver path
- Authentication credentials

### 3. `.env-ui`
Issuer node UI configuration.

**Key Settings:**
- UI authentication credentials
- External service URLs (IPFS, schema tools)
- Feature flags

---

## Deployment Steps

### Step 1: Navigate to Issuer Node Directory

\`\`\`bash
cd /Users/iamdoraemon/Desktop/github.com/shibaone/identity-stack/issuer-node
\`\`\`

### Step 2: Verify Configuration Files

The configuration files should already be in place. Verify their existence:

\`\`\`bash
ls -la .env-issuer .env-ui resolvers_settings.yaml
\`\`\`

**Expected Output:**
\`\`\`
-rw-r--r--  1 user  staff  9876  .env-issuer
-rw-r--r--  1 user  staff  1234  .env-ui
-rw-r--r--  1 user  staff  5678  resolvers_settings.yaml
\`\`\`

### Step 3: Review and Update Contract Addresses

**IMPORTANT:** Open `resolvers_settings.yaml` and verify/update the contract addresses:

\`\`\`bash
# Edit the file
nano resolvers_settings.yaml

# Look for these sections and update if needed:
# shibarium:
#   testnet:
#     contractAddress: 0xBF2E9797ae55e66Ac6BdbF04859365C6F2155Fc0  # State contract
#     rhsSettings:
#       contractAddress: 0xD8c3C751dfB270A77B2023791c818B40E8Aaf578  # RHS contract
#
#   main:
#     contractAddress: 0x0000...  # TODO: Update for mainnet
#     rhsSettings:
#       contractAddress: 0x0000...  # TODO: Update for mainnet
\`\`\`

**For Puppynet (testnet)**, the addresses from `addresses.puppynet.json` are already configured.

**For Mainnet**, replace `0x0000...` placeholders with your deployed contract addresses.

### Step 4: Start the Issuer Node Stack

Use the project's `make` target to start all services:

\`\`\`bash
# Start API, UI, Postgres, Redis using images from privadoid registry
make run-all-registry
\`\`\`

This command will:
1. Pull Docker images from privadoid registry
2. Start PostgreSQL database
3. Start Redis cache
4. Start Issuer API server
5. Start Issuer UI server

**Wait Time**: Initial startup takes 2-3 minutes while:
- Database initializes
- Migrations run
- Services become ready

### Step 5: Verify Services are Running

Check all containers are up:

\`\`\`bash
docker ps
\`\`\`

**Expected Output (4 containers):**
\`\`\`
CONTAINER ID   IMAGE                                    STATUS         PORTS                    NAMES
abc123...      privadoid/issuer-node-ui:latest         Up 1 minute    0.0.0.0:8088->8088/tcp   issuer-ui
def456...      privadoid/issuer-node-api:latest        Up 1 minute    0.0.0.0:3001->3001/tcp   issuer-api
ghi789...      postgres:14                             Up 2 minutes   0.0.0.0:5432->5432/tcp   issuer-postgres
jkl012...      redis:7-alpine                          Up 2 minutes   0.0.0.0:6379->6379/tcp   issuer-redis
\`\`\`

### Step 6: Check Service Health

**API Health Check:**
\`\`\`bash
curl -s http://localhost:3001/status
# or
curl -s http://localhost:3001/health
\`\`\`

**Expected Response:**
\`\`\`json
{
  "status": "ok",
  "timestamp": "2025-09-30T..."
}
\`\`\`

**Check API Logs:**
\`\`\`bash
docker logs issuer-api --tail 50
\`\`\`

Look for:
- ✅ "Server started on port 3001"
- ✅ "Database connection established"
- ✅ "Redis connection established"
- ⚠️ No errors about missing contracts or invalid configuration

---

## Post-Deployment Setup

### Step 7: Import Private Key to KMS

**CRITICAL**: Your private key must have BONE tokens for gas fees.

\`\`\`bash
# Replace with your actual private key (with 0x prefix)
make private_key=0xYOUR_PRIVATE_KEY_HERE import-private-key-to-kms
\`\`\`

**Expected Output:**
\`\`\`
✅ Private key imported successfully to KMS
Key will be used for: pbkey
\`\`\`

**Security Note**:
- For production, use Vault or AWS KMS instead of localstorage
- Never commit private keys to version control
- Rotate keys regularly

### Step 8: Verify Private Key Balance

Check your key has sufficient BONE tokens:

\`\`\`bash
# For Puppynet
curl -s https://puppynet.shibrpc.com \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0",
    "method":"eth_getBalance",
    "params":["YOUR_ADDRESS", "latest"],
    "id":1
  }' | jq .
\`\`\`

**Recommended Balance:**
- **Puppynet Testing**: 10+ BONE
- **Mainnet Production**: 100+ BONE (for long-term operations)

**Get Puppynet Testnet Tokens:**
- Contact Shibarium team via Discord/Telegram
- Community faucet (if available)
- Ask in Shibarium developer channels

---

## Smoke Tests

### Test 1: UI Access

**Open UI in Browser:**
\`\`\`
http://localhost:8088
\`\`\`

**Login Credentials:**
- Username: `user-ui`
- Password: `password-ui`

**Expected Result:**
- ✅ Login page appears
- ✅ Successfully logs in
- ✅ Dashboard shows no errors
- ✅ Can navigate to "Identities" and "Schemas" pages

### Test 2: API Authentication

Test API access with Basic Auth:

\`\`\`bash
curl -s -u user-issuer:password-issuer http://localhost:3001/api/v1/health
\`\`\`

**Expected Response:**
\`\`\`json
{
  "status": "healthy",
  "services": {
    "database": "connected",
    "redis": "connected",
    "blockchain": "ready"
  }
}
\`\`\`

### Test 3: Create Identity

Create a new identity on Puppynet:

\`\`\`bash
curl -s -u user-issuer:password-issuer \
  -X POST http://localhost:3001/api/v1/identities \
  -H "Content-Type: application/json" \
  -d '{
    "didMetadata": {
      "method": "polygonid",
      "blockchain": "shibarium",
      "network": "testnet"
    }
  }' | jq .
\`\`\`

**Expected Response:**
\`\`\`json
{
  "identifier": "did:polygonid:shibarium:testnet:2qFPwV...",
  "state": {
    "claimsTreeRoot": "0x...",
    "state": "0x...",
    "status": "created"
  }
}
\`\`\`

**Troubleshooting Identity Creation:**
- If it fails, check API logs: `docker logs issuer-api --tail 100`
- Verify network configuration in `resolvers_settings.yaml`
- Ensure contracts are deployed and addresses are correct

### Test 4: List Identities

\`\`\`bash
curl -s -u user-issuer:password-issuer http://localhost:3001/api/v1/identities | jq .
\`\`\`

**Expected Response:**
\`\`\`json
[
  {
    "identifier": "did:polygonid:shibarium:testnet:2qFPwV...",
    "createdAt": "2025-09-30T..."
  }
]
\`\`\`

### Test 5: Import Schema (Optional)

Create a simple Age credential schema:

\`\`\`bash
curl -s -u user-issuer:password-issuer \
  -X POST http://localhost:3001/api/v1/schemas \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://raw.githubusercontent.com/iden3/claim-schema-vocab/main/schemas/json-ld/kyc-v3.json-ld",
    "schemaType": "AgeCredential"
  }' | jq .
\`\`\`

### Test 6: Monitor On-Chain State Publishing

Watch for state transitions being published:

\`\`\`bash
# Follow API logs
docker logs -f issuer-api | grep -i "state transition"
\`\`\`

**What to Look For:**
- "Publishing state transition to chain..."
- "State transition confirmed on chain"
- Transaction hash and block number

**Timeline:**
- State publishing happens every `ISSUER_ONCHAIN_PUBLISH_STATE_FREQUENCY` (default: 1m)
- First state publish after identity creation: 1-2 minutes
- Subsequent publishes: On schedule if there are pending states

---

## Troubleshooting

### Issue 1: Containers Won't Start

**Symptoms:**
- `docker ps` shows exited containers
- Containers restart continuously

**Solutions:**

1. **Check logs for specific container:**
   \`\`\`bash
   docker logs issuer-api
   docker logs issuer-postgres
   \`\`\`

2. **Port conflicts:**
   \`\`\`bash
   # Check if ports are already in use
   lsof -i :3001  # API port
   lsof -i :8088  # UI port
   lsof -i :5432  # Postgres port
   lsof -i :6379  # Redis port
   \`\`\`

3. **Restart stack:**
   \`\`\`bash
   docker-compose down
   make run-all-registry
   \`\`\`

### Issue 2: Database Connection Errors

**Symptoms:**
- API logs show "database connection failed"
- `ISSUER_DATABASE_URL` connection errors

**Solutions:**

1. **Verify Postgres is running:**
   \`\`\`bash
   docker logs issuer-postgres
   \`\`\`

2. **Test database connectivity:**
   \`\`\`bash
   docker exec -it issuer-postgres psql -U polygonid -d platformid -c "SELECT 1;"
   \`\`\`

3. **Check credentials match `.env-issuer`:**
   - User: `polygonid`
   - Password: `polygonid`
   - Database: `platformid`

### Issue 3: API Returns 401 Unauthorized

**Symptoms:**
- All API requests return 401
- UI can't connect to API

**Solutions:**

1. **Verify credentials in `.env-issuer`:**
   \`\`\`bash
   grep "ISSUER_API_AUTH" .env-issuer
   \`\`\`

2. **Test with correct credentials:**
   \`\`\`bash
   curl -u user-issuer:password-issuer http://localhost:3001/api/v1/health
   \`\`\`

3. **Check API logs for auth errors:**
   \`\`\`bash
   docker logs issuer-api | grep -i auth
   \`\`\`

### Issue 4: Identity Creation Fails

**Symptoms:**
- POST `/api/v1/identities` returns 500 error
- "Invalid network" or "Contract not found" errors

**Solutions:**

1. **Verify `resolvers_settings.yaml` configuration:**
   \`\`\`bash
   cat resolvers_settings.yaml | grep -A 10 "shibarium:"
   \`\`\`

2. **Check contract addresses are correct:**
   - State contract must be deployed
   - Addresses must match network (Puppynet/Mainnet)

3. **Verify RPC endpoint is accessible:**
   \`\`\`bash
   curl -s https://puppynet.shibrpc.com \
     -X POST \
     -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'
   \`\`\`

   **Expected:** `{"jsonrpc":"2.0","id":1,"result":"0x9d"}` (157 in hex)

4. **Check API can reach RPC:**
   \`\`\`bash
   docker exec -it issuer-api curl -s https://puppynet.shibrpc.com \
     -X POST -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","method":"eth_chainId","params":[],"id":1}'
   \`\`\`

### Issue 5: State Transition Fails (Out of Gas)

**Symptoms:**
- "Insufficient funds for gas" errors
- "Transaction failed" in logs
- State stays "pending" and never confirms

**Solutions:**

1. **Check private key balance:**
   \`\`\`bash
   # Get your address from KMS or calculate from private key
   # Then check balance:
   curl -s https://puppynet.shibrpc.com \
     -X POST -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","method":"eth_getBalance","params":["YOUR_ADDRESS","latest"],"id":1}' | jq .
   \`\`\`

2. **Fund your address with BONE tokens**

3. **Check gas price settings in `resolvers_settings.yaml`:**
   - `maxGasPrice`: Ensure it's high enough for current network conditions
   - `defaultGasLimit`: Try increasing if transactions revert

4. **Monitor gas prices on network:**
   - Check block explorer for current gas prices
   - Adjust `maxGasPrice` accordingly

### Issue 6: Redis Connection Errors

**Symptoms:**
- "redis: connection refused"
- Cache errors in logs

**Solutions:**

1. **Check Redis is running:**
   \`\`\`bash
   docker logs issuer-redis
   \`\`\`

2. **Test Redis connectivity:**
   \`\`\`bash
   docker exec -it issuer-redis redis-cli PING
   \`\`\`

   **Expected:** `PONG`

3. **Verify `ISSUER_CACHE_URL` in `.env-issuer`:**
   - Should be: `redis://@redis:6379/1`
   - Hostname `redis` matches docker-compose service name

### Issue 7: UI Shows Blank Page or Errors

**Symptoms:**
- UI loads but shows errors
- Can't connect to API
- CORS errors in browser console

**Solutions:**

1. **Check browser console (F12):**
   - Look for CORS errors
   - Note any failed API requests

2. **Verify CORS settings in `.env-issuer`:**
   \`\`\`bash
   grep "CORS" .env-issuer
   \`\`\`

   Should include: `http://localhost:8088`

3. **Check UI logs:**
   \`\`\`bash
   docker logs issuer-ui
   \`\`\`

4. **Verify API_URL environment in UI:**
   - UI should connect to `http://localhost:3001`
   - Check UI container environment variables

### Issue 8: Schema Import Fails

**Symptoms:**
- Can't import schemas from IPFS or URLs
- "Schema validation failed" errors

**Solutions:**

1. **Test IPFS gateway connectivity:**
   \`\`\`bash
   curl -s https://ipfs.io/ipfs/QmTest
   \`\`\`

2. **Try alternative IPFS gateway in `.env-issuer`:**
   - `https://gateway.pinata.cloud`
   - `https://cloudflare-ipfs.com`

3. **Validate schema JSON-LD format:**
   - Ensure schema follows W3C VC data model
   - Use schema validator tools

---

## Production Checklist

### Security
- [ ] Change default credentials in `.env-issuer` and `.env-ui`
- [ ] Switch KMS to Vault or AWS (away from localstorage)
- [ ] Set up TLS/HTTPS with reverse proxy (Nginx/Caddy/Traefik)
- [ ] Configure firewall rules (only expose 443/80, block direct access to 3001/8088)
- [ ] Rotate private keys regularly
- [ ] Set `ISSUER_UI_INSECURE=false`
- [ ] Review and restrict CORS origins
- [ ] Enable audit logging
- [ ] Set up monitoring and alerting

### Infrastructure
- [ ] Use production-grade database (managed Postgres)
- [ ] Set up database backups and replication
- [ ] Configure Redis persistence or use managed Redis
- [ ] Set up log aggregation (ELK, Splunk, Datadog)
- [ ] Configure resource limits in docker-compose
- [ ] Set up health check endpoints monitoring
- [ ] Configure auto-restart policies

### Network Configuration
- [ ] Deploy contracts to Shibarium Mainnet
- [ ] Update `resolvers_settings.yaml` with mainnet addresses
- [ ] Verify mainnet RPC endpoints are production-ready
- [ ] Test on Puppynet first, then migrate to mainnet
- [ ] Set up multiple RPC endpoints for redundancy
- [ ] Monitor RPC rate limits

### URLs and Endpoints
- [ ] Update `ISSUER_SERVER_URL` to public HTTPS URL
- [ ] Configure proper `ISSUER_UNIVERSAL_LINKS_BASE_URL`
- [ ] Set up DNS for issuer domain
- [ ] Configure reverse proxy with TLS certificates
- [ ] Test deep linking to mobile wallets

### Monitoring
- [ ] Set up gas balance alerts (notify when low)
- [ ] Monitor state transition success rate
- [ ] Track API error rates
- [ ] Monitor database size and growth
- [ ] Set up uptime monitoring
- [ ] Create dashboard for key metrics

### Gas Management
- [ ] Fund production private key with ample BONE
- [ ] Set up automatic balance monitoring
- [ ] Configure alerts for low balance
- [ ] Document gas refilling procedures
- [ ] Test emergency procedures if key runs out of gas

### Backup and Disaster Recovery
- [ ] Document backup procedures
- [ ] Test database restore procedures
- [ ] Back up KMS keys securely
- [ ] Document failover procedures
- [ ] Create runbooks for common incidents

### Testing Before Production
- [ ] Full end-to-end test on Puppynet
- [ ] Issue test credentials
- [ ] Verify credentials in mobile wallet
- [ ] Test revocation flow
- [ ] Load test API endpoints
- [ ] Test state transition under load

---

## Additional Resources

### Documentation
- **Privado ID Docs**: https://docs.privado.id
- **Polygon ID Docs**: https://devs.polygonid.com
- **Iden3 Protocol**: https://docs.iden3.io

### Shibarium Network Info
- **Puppynet RPC**: https://puppynet.shibrpc.com
- **Mainnet RPC**: https://www.shibrpc.com
- **Puppynet Chain ID**: 157
- **Mainnet Chain ID**: 109

### Contract Addresses
- See `../addresses.puppynet.json` for Puppynet deployments
- See `resolvers_settings.yaml` for all configured networks

### Support Channels
- **Shibarium Discord**: Join developer channels
- **Polygon ID Discord**: https://discord.gg/0xpolygonid
- **GitHub Issues**: File issues in respective repos

### Useful Commands

**View all logs:**
\`\`\`bash
docker-compose logs -f
\`\`\`

**Restart single service:**
\`\`\`bash
docker-compose restart issuer-api
\`\`\`

**Stop all services:**
\`\`\`bash
docker-compose down
\`\`\`

**Stop and remove all data:**
\`\`\`bash
docker-compose down -v  # WARNING: Deletes database!
\`\`\`

**Access database:**
\`\`\`bash
docker exec -it issuer-postgres psql -U polygonid -d platformid
\`\`\`

**Access Redis:**
\`\`\`bash
docker exec -it issuer-redis redis-cli
\`\`\`

---

## Quick Reference

### Service URLs
| Service | URL | Credentials |
|---------|-----|-------------|
| API | http://localhost:3001 | user-issuer / password-issuer |
| UI | http://localhost:8088 | user-ui / password-ui |
| Postgres | localhost:5432 | polygonid / polygonid |
| Redis | localhost:6379 | (no password) |

### Key Files
| File | Purpose |
|------|---------|
| `.env-issuer` | Main API configuration |
| `.env-ui` | UI configuration |
| `resolvers_settings.yaml` | Network definitions |
| `localstoragekeys/` | KMS key storage (gitignored) |

### Network Details
| Network | Chain ID | RPC | State Contract |
|---------|----------|-----|----------------|
| Puppynet | 157 | https://puppynet.shibrpc.com | 0xBF2E9797ae55e66Ac6BdbF04859365C6F2155Fc0 |
| Mainnet | 109 | https://www.shibrpc.com | TODO: Deploy first |

---

**End of Runbook**

For questions or issues, refer to the Troubleshooting section or reach out to Shibarium/Polygon ID communities.
