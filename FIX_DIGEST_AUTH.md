# Digest Authentication Header Fix

This fork contains a fix for preserving custom headers during digest authentication.

## Problem
When using digest authentication, the original implementation only preserved the `User-Agent` header from the original request. All other custom headers (including those passed via nuclei's `-H` flag) were discarded.

## Solution
Modified `do.go` to add:
- `doDigestAuth()` method that wraps the digest transport
- `headerPreservingDigestTransport` struct that preserves ALL headers from the original HTTP request
- Headers are now copied to the digest auth request before execution

## Changes
- **File Modified**: `do.go`
- **Lines Added**: ~53 lines for header preservation logic

## Testing
Tested with nuclei using digest authentication and custom headers:
```bash
nuclei -target http://localhost:8888 -t template.yaml -H 'X-Custom-Header: value'
```

With a template containing:
```yaml
digest-username: "user"
digest-password: "pass"
```

**Result**: Custom headers are now preserved in both the initial request and the authenticated request.

## Technical Details

### Before
```go
// Only User-Agent header preserved
resp, err = digestTransport.RoundTrip(req.Request)
```

### After
```go
// All headers preserved
resp, err = c.doDigestAuth(digestTransport, req.Request)
```

The `doDigestAuth` method creates a `headerPreservingDigestTransport` wrapper that:
1. Clones all headers from the original request
2. Creates the digest auth request
3. Copies ALL headers to the digest request
4. Executes the request with preserved headers

## Usage in Nuclei
To use this fixed version in nuclei, add to `go.mod`:
```go
replace github.com/projectdiscovery/retryablehttp-go => github.com/l-teles/retryablehttp-go v1.3.7-0.YYYYMMDDHHMMSS-COMMITHASH
```

Where YYYYMMDDHHMMSS is the commit timestamp and COMMITHASH is from:
```bash
git log -1 --format="%H" | cut -c1-12
```

Then run:
```bash
go mod tidy
go build
```

## Upstream Contribution
This fix should be submitted to the upstream projectdiscovery/retryablehttp-go repository.
