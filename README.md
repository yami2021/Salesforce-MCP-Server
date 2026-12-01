****Salesforce MCP Server****

A comprehensive Model Context Protocol (MCP) server that provides seamless Salesforce integration for AI development tools like Claude Desktop, Cline, and other MCP-compatible clients.

**🚀 Features**
17 Comprehensive Tools
🔍 Query & Search Tools
execute-soql - Execute SOQL queries with auto-bulk switching and pagination
execute-sosl - Multi-object search with result aggregation
describe-sobject - SObject metadata with intelligent caching

⚡ Apex Development Tools
execute-apex - Anonymous Apex execution with debug log capture
run-apex-tests - Apex test execution with coverage reporting
get-apex-logs - Debug log retrieval with filtering

📊 Data Management Tools
create-record - Single/bulk record creation with auto-bulk switching
get-record - Record retrieval with field selection
update-record - Single/bulk record updates with validation
delete-record - Single/bulk record deletion
upsert-record - External ID-based upsert operations

🔧 Metadata Tools (Component-Based)
list-metadata-types - Discover metadata types
deploy-metadata - Deploy individual metadata components (e.g., ApexClass, CustomObject) from files or JSON
deploy-bundle - Deploy a metadata bundle (e.g., LWC) from a directory path
retrieve-metadata - Retrieve individual metadata components, with an option to save to a file
check-deploy-status - Check the status of a deployment

🔗 Connection Tools
test-connection - Connection validation and health monitoring
Key Capabilities
🔄 Auto-Bulk Switching - Intelligent API selection for optimal performance
🔐 Dual Authentication - OAuth2 and Username/Password support
⚡ Smart Caching - 1-hour TTL for SObject metadata
🛡️ Type Safety - Full TypeScript implementation with runtime validation
📝 Comprehensive Logging - Detailed debugging and monitoring
🔍 Raw Error Exposure - Preserve exact Salesforce errors for debugging
