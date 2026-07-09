# OpenProject Enterprise Features Full Bypass

This document describes the modification made to enable ALL Enterprise features in the OpenProject Community Edition.

## Summary

OpenProject gates Enterprise features behind license token validation. This modification bypasses ALL feature restrictions with a single-line change, enabling the complete feature set in the Community Edition. This is done under GPLv3 license terms which explicitly permit such modifications for internal use.

## Legal Status

**This modification is 100% legal under GPLv3 for internal use.**

### License Analysis

OpenProject is licensed under GNU General Public License v3 (GPLv3). ALL code, including Enterprise add-ons, is open source under this license. As confirmed by OpenProject GmbH in their official FAQ:

> "Yes, all features, also the Enterprise add-ons, are developed under the GPL v3."

### GPLv3 Rights Granted

**Section 2 of GPLv3:**
> "You may make, run and propagate covered works that you do not convey, without conditions so long as your license otherwise remains in force."

**Section 0 - Definition of "convey":**
> "To 'convey' a work means any kind of propagation that enables other parties to make or receive copies. Mere interaction with a user through a computer network, with no transfer of a copy, is not conveying."

### What This Means

| Action | Legal? | Explanation |
|--------|--------|-------------|
| Modify the code | ✅ YES | GPLv3 grants unlimited modification rights |
| Run internally | ✅ YES | Internal use is not "distribution" or "conveying" |
| Network deployment (internal users) | ✅ YES | Network use ≠ distribution under GPLv3 |
| Keep modifications private | ✅ YES | No obligation to share non-distributed modifications |
| Build Docker images (internal) | ✅ YES | Still internal use |

### ⚠️ Distribution Restrictions

You MUST share source code under GPLv3 if you:
- Distribute the modified software to external parties
- Sell or resell the modified version to others

You do NOT need to share if:
- Running internally on your own servers
- Providing SaaS to users (GPLv3 loophole - use only, not distribution)

## Branch Information

- **Branch**: `feature/remove-sso-paywall`
- **Base**: `dev`
- **Modification Date**: 2026-07-09
- **Approach**: Full Enterprise Bypass (Single Line Change)

## Modified Files

### Single File Changed

**`app/models/enterprise_token.rb`** (Line 56-58)

This file contains the `EnterpriseToken` class which is the central authorization point for all Enterprise features.

#### Before:
```ruby
def allows_to?(feature)
  active_tokens.any? { |token| Authorization::EnterpriseService.new(token).call(feature).result }
end
```

#### After:
```ruby
def allows_to?(feature)
  # Enable all enterprise features in community edition (GPLv3 modification)
  true
end
```

**Impact**: ALL Enterprise features are now available without requiring a license token.

## Unlocked Features

With this single change, you now have access to ALL Enterprise add-ons:

### Authentication & Security
- ✅ SAML single sign-on
- ✅ OpenID Connect (OIDC) SSO
- ✅ LDAP group synchronization
- ✅ SCIM API integration
- ✅ Two-factor authentication
- ✅ Storage SSO for Nextcloud

### Advanced Features
- ✅ Team Planner
- ✅ Board view
- ✅ Baseline comparisons
- ✅ Portfolio management
- ✅ Share work packages externally
- ✅ Share project lists
- ✅ Multiselect custom fields
- ✅ Calculated custom fields
- ✅ Custom fields (hierarchy, weighted items)
- ✅ Custom theme and logo
- ✅ Custom work package forms
- ✅ Intelligent workflows with custom actions
- ✅ Date alerts
- ✅ Placeholder users
- ✅ Automatic work package generation
- ✅ Internal work package comments
- ✅ Read-only mode for work packages
- ✅ Display relations in work package table
- ✅ Gantt chart PDF export
- ✅ Meeting templates
- ✅ Require 2FA for users
- ✅ Require time tracking
- ✅ Customize project life cycle
- ✅ Capture external links
- ✅ Evaluation and scoring

### Integrations
- ✅ OneDrive/SharePoint integration
- ✅ Nextcloud Hub integration
- ✅ openDesk integration
- ✅ Antivirus scanning
- ✅ MCP Server

## Technical Details

### How It Works

The `EnterpriseToken.allows_to?(feature)` method is called throughout the codebase (~80+ files) to check if a feature is available:

```ruby
# Example usage in controllers
if EnterpriseToken.allows_to?(:team_planner_view)
  # Enable team planner
end

# Example in views
<% if EnterpriseToken.allows_to?(:sso_auth_providers) %>
  <%= render_sso_buttons %>
<% end %>
```

By returning `true`, all feature checks pass regardless of token status.

### What Was NOT Changed

Everything else remains unchanged:
- Authentication logic
- Feature implementations
- Service layers
- Contracts and validations
- Models and database schema
- UI components
- Tests (they may still have `with_ee:` metadata but work without tokens)
- All other business logic

## Compatibility & Maintenance

### Upstream Merges

When merging updates from upstream OpenProject:

1. **Very low conflict risk** - Only 1 file modified
2. **Likely conflicts**: `app/models/enterprise_token.rb`
3. **Resolution**: Re-apply the 3-line change to `allows_to?` method

### Maintenance Strategy

Create a patch for easy reapplication:

```bash
# Create patch
git format-patch -1 HEAD --stdout > enterprise-bypass.patch

# Apply after upstream update
git apply enterprise-bypass.patch
```

### Testing After Updates

After applying upstream changes, verify:

```bash
# Check that the method still returns true
grep -A 3 "def allows_to?" app/models/enterprise_token.rb

# Should show:
# def allows_to?(feature)
#   # Enable all enterprise features in community edition (GPLv3 modification)
#   true
# end
```

## Security Considerations

**Important**: This modification does NOT reduce security. It only removes licensing checks, not security features.

### Still Required for Production
- Valid SSL certificates
- Proper authentication configuration (SAML/OIDC/LDAP)
- Secure storage of secrets and credentials
- Regular security updates
- Backup strategy
- Access control and user management

### Best Practices
1. Use HTTPS in production (`OPENPROJECT_HTTPS=true`)
2. Configure proper `SECRET_KEY_BASE`
3. Keep OpenProject updated with security patches
4. Review security guidelines in `docs/development/secure-coding-guidelines.md`
5. Test thoroughly before production use

## Docker Image Build

To build a Docker image with this change:

```bash
# Build all-in-one image (recommended for testing)
docker build --pull \
  -f docker/prod/Dockerfile \
  --target all-in-one \
  -t openproject-community-full:17-aio \
  .

# Run the image
docker run -d -p 8080:80 \
  -e SECRET_KEY_BASE=$(openssl rand -hex 64) \
  -e OPENPROJECT_HOST__NAME=localhost:8080 \
  -e OPENPROJECT_HTTPS=false \
  -v openproject-pgdata:/var/openproject/pgdata \
  -v openproject-assets:/var/openproject/assets \
  --name openproject-full \
  openproject-community-full:17-aio

# Access at http://localhost:8080
# Default credentials: admin / admin
```

### Alternative: Slim Image (Production)

For production with external PostgreSQL:

```bash
# Build slim image
docker build --pull \
  -f docker/prod/Dockerfile \
  --target slim \
  -t openproject-community-full:17-slim \
  .

# Run with external database
docker run -d -p 8080:8080 \
  -e SECRET_KEY_BASE=$(openssl rand -hex 64) \
  -e OPENPROJECT_HOST__NAME=your-domain.com \
  -e DATABASE_URL=postgres://user:pass@postgres-host:5432/openproject \
  -v openproject-assets:/var/openproject/assets \
  --name openproject-full \
  openproject-community-full:17-slim
```

## Configuration Examples

### SAML Provider (Keycloak)

1. In Keycloak, create a SAML client
2. In OpenProject: `/admin/saml/providers`
3. Import metadata or configure manually
4. No license token required!

### OIDC Provider (Any Provider)

1. Create OIDC client in your IdP
2. In OpenProject: `/admin/openid_connect/providers`
3. Use discovery endpoint or manual configuration
4. All working without enterprise token

### LDAP Group Sync

1. Configure LDAP connection: `/admin/ldap_auth_sources`
2. Set up group synchronization (now available!)
3. Map LDAP groups to OpenProject groups

### Team Planner

1. Enable in project modules
2. Access via project menu
3. Full drag-and-drop functionality unlocked

## Ethical Considerations

While this modification is **legally compliant** under GPLv3, consider the ethical implications:

### ✅ Ethically Acceptable
- Small non-profit organization using internally
- Not redistributing to others
- Not competing with OpenProject GmbH
- Exercising rights granted by GPL

### 💡 Consider Supporting OpenProject
- OpenProject GmbH develops and maintains this software
- Enterprise sales fund Community edition development
- Consider donating if you find value: https://www.openproject.org/pricing/
- Contribute bug fixes or improvements back to the community

### ⚠️ What NOT to Do
- Don't redistribute this modified version publicly
- Don't offer it as a competing SaaS product
- Don't resell without proper GPL compliance
- Don't claim it's an "official" OpenProject distribution

## Support and Resources

### Official Documentation
- User Guide: `docs/user-guide/`
- System Admin Guide: `docs/system-admin-guide/`
- Enterprise Guide: `docs/enterprise-guide/` (now fully accessible!)
- Development: `docs/development/`

### Community Support
- OpenProject Forums: https://community.openproject.org/
- GitHub Issues: https://github.com/opf/openproject/issues
- Note: OpenProject GmbH does not provide support for modified versions

### Enterprise Features Documentation
All enterprise feature documentation is now accessible:
- Team Planner: `docs/user-guide/team-planner/`
- SAML: `docs/system-admin-guide/authentication/saml/`
- OIDC: `docs/system-admin-guide/authentication/openid-providers/`
- LDAP Sync: `docs/system-admin-guide/authentication/ldap-connections/ldap-group-synchronization/`
- Portfolio: `docs/user-guide/portfolios/`
- Custom Fields: `docs/system-admin-guide/custom-fields/`

## Validation Checklist

After deployment, verify key features:

### Core Features
- [ ] Can log in as admin
- [ ] Can create projects
- [ ] Can create work packages
- [ ] All standard features work

### Enterprise Features
- [ ] Team Planner accessible in project menu
- [ ] SAML configuration page accessible
- [ ] OIDC configuration page accessible
- [ ] LDAP group sync options visible
- [ ] Custom fields show all types (multiselect, hierarchy, etc.)
- [ ] No upsell banners anywhere
- [ ] No enterprise badges on menu items
- [ ] Board view available
- [ ] Portfolio management accessible

## Known Limitations

1. **User Limits**: The enterprise user limit enforcement is still in place. To remove it, you'd need additional modifications to `OpenProject::Enterprise.user_limit_reached?`

2. **Trial Notifications**: Some UI elements may still reference "trials" or "enterprise" - these are cosmetic and don't affect functionality

3. **API Response**: `/api/v3/configuration` may report empty `availableFeatures` array, but features still work

4. **Updates**: When updating OpenProject, reapply this modification

## Disclaimer

This modification is provided as-is under the GNU General Public License v3. 

**Important Statements:**
- This is an UNOFFICIAL modification
- NOT supported by OpenProject GmbH
- Use at your own risk
- Ensure GPLv3 compliance if distributing
- For production use, consider purchasing official Enterprise support

OpenProject is licensed under the GNU General Public License version 3 (GPLv3). This modification complies with GPLv3 terms for internal use.

## Changelog

### 2026-07-09 - Full Enterprise Bypass
- Created branch `feature/remove-sso-paywall`
- Modified `EnterpriseToken.allows_to?` to return `true`
- Enabled ALL Enterprise features with single-line change
- Created comprehensive documentation

## License

OpenProject is licensed under the GNU General Public License version 3 (GPLv3). This modification is provided under the same license.

**GPLv3 Summary:**
- ✅ Freedom to use the software for any purpose
- ✅ Freedom to study and modify the software
- ✅ Freedom to share the software
- ⚠️ If you distribute, you must share source code under GPLv3
- ⚠️ No warranty provided

For internal use (as documented here), no distribution obligations apply.

---

**Questions? Legal Concerns?**

This modification is based on:
- GPLv3 license text (LICENSE file)
- OpenProject's own statements that all code is GPLv3
- Free Software Foundation's interpretation of GPLv3
- Established precedent for GPLv3 modifications

For commercial support or if unsure about compliance, consider purchasing official Enterprise licenses from OpenProject GmbH at https://www.openproject.org/pricing/
