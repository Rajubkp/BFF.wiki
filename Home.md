Welcome to the BFF wiki!
<html>
<body>
<!--StartFragment--><h1><span>Next.js BFF Implementation and Azure DevOps CI/CD Guide</span></h1><p><strong><span>Document purpose:</span></strong><span> Reusable implementation guide for Next.js applications using Backend-for-Frontend (BFF) to secure APIM subscription keys.</span></p><p><strong><span>Reference implementation:</span></strong><span> IT Procurement Web Application</span><br><strong><span>Hosting:</span></strong><span> Azure App Service – Windows</span><br><strong><span>Runtime:</span></strong><span> Node.js 20.x</span><br><strong><span>Framework:</span></strong><span> Next.js 15.x</span><br><strong><span>Deployment:</span></strong><span> Azure DevOps YAML Build Pipeline + Classic Release Pipeline</span></p><div><hr></div><h1><span>1. Introduction</span></h1><h2><span>1.1 What is BFF?</span></h2><p><span>Backend-for-Frontend (BFF) is an architectural pattern in which a dedicated backend layer sits between the frontend application and backend APIs.</span></p><p><span>In a traditional frontend implementation, the browser directly communicates with Azure API Management (APIM).</span></p><p><span>If the APIM subscription key is configured in frontend code, it can be exposed through:</span></p><ul><li><p><span>Browser Developer Tools.</span></p></li><li><p><span>Network request headers.</span></p></li><li><p><span>JavaScript bundles.</span></p></li><li><p><span>Browser source inspection.</span></p></li></ul><p><span>This creates a security risk because users can inspect and potentially reuse the subscription key.</span></p><p><span>BFF addresses this by moving API communication and subscription-key handling to the server side.</span></p><p><span>The browser communicates with the Next.js BFF, and the BFF communicates with APIM using the subscription key stored in server-side configuration.</span></p><h2><span>1.2 Why do we need BFF?</span></h2><p><span>The main objectives are:</span></p><ol start="1"><li><p><span>Prevent APIM subscription keys from being exposed in browser requests.</span></p></li><li><p><span>Centralize backend API communication.</span></p></li><li><p><span>Keep sensitive configuration on the server.</span></p></li><li><p><span>Provide a controlled interface between the frontend and backend APIs.</span></p></li><li><p><span>Simplify environment-specific configuration management.</span></p></li><li><p><span>Improve the security of frontend-to-backend communication.</span></p></li></ol><h1><span>2. Architecture</span></h1><h2><span>2.1 Traditional architecture (without BFF)</span></h2><p><span>In the traditional implementation:</span></p><p><span>Browser → APIM → Backend API</span></p><p><span>The frontend directly sends requests to APIM and must provide the subscription key.</span></p><p><span>This exposes the subscription key in browser network requests.</span></p><h2><span>2.2 Architecture with BFF</span></h2><p><span>The new architecture:</span></p><p><span>Browser → Next.js BFF → APIM → Backend API</span></p><p><span>Detailed request flow:</span></p><ol start="1"><li><p><span>User opens the Next.js application.</span></p></li><li><p><span>Frontend makes an API request to the Next.js BFF.</span></p></li><li><p><span>BFF receives the request through a Next.js API route.</span></p></li><li><p><span>BFF reads the APIM subscription key from server-side environment variables.</span></p></li><li><p><span>BFF adds the subscription key to the APIM request headers.</span></p></li><li><p><span>APIM validates the subscription key.</span></p></li><li><p><span>APIM forwards the request to the respective backend API.</span></p></li><li><p><span>The response returns through BFF to the frontend.</span></p></li></ol><h2><span>2.3 Architecture diagram</span></h2><pre><code><span>+---------------------------+
|       User Browser        |
|                           |
|    Next.js Frontend       |
+-------------+-------------+
              |
              | Request
              | No APIM Key
              v
+---------------------------+
|       Next.js BFF         |
|                           |
|  /api/bff/[...path]       |
|                           |
|  Reads server-side key    |
|  from App Service config  |
+-------------+-------------+
              |
              | Adds APIM subscription key
              | Server-to-server request
              v
+---------------------------+
|     Azure API Management  |
|                           |
|  Validates subscription   |
|  key and forwards request |
+-------------+-------------+
              |
              v
+---------------------------+
|       Backend APIs        |
+---------------------------+</span></code></pre><p><strong><span>Security benefit:</span></strong><span> The APIM subscription key is not required in browser requests or frontend JavaScript bundles.</span></p><p><span>Note: BFF does not replace authentication and authorization. The application must still authenticate users, authorize API operations, validate incoming requests, and prevent unauthorized proxy access.</span></p><h1><span>3. Components and prerequisites</span></h1><p><span>The following components are required.</span></p>
Component | Purpose
-- | --
Next.js 15.x | Frontend and BFF hosting
Node.js 20.x | Application runtime
Next.js API routes | BFF implementation
Azure API Management | Backend API gateway
APIM subscription key | Server-side API gateway authentication
Azure App Service | Application hosting
Azure DevOps | Build automation
Classic Release Pipeline | Deployment automation
Azure Key Vault | Secure secret storage
IISNode | Windows App Service Node.js hosting in the reference implementation

<p><span>The overall build and release architecture can remain consistent.</span></p><h1><span>14. Final Architecture and Deployment Flow</span></h1><pre><code><span>Developer commits code
        |
        v
Azure DevOps YAML Build
        |
        v
Install Node.js
        |
        v
Restore npm cache
        |
        v
Install dependencies
        |
        v
Next.js build
        |
        v
Prepare standalone IIS package
        |
        v
Validate runtime dependencies
        |
        v
Create ZIP artifact
        |
        v
Publish drop artifact
        |
        v
Classic Release Pipeline
        |
        v
Azure App Service
        |
        v
Next.js Frontend + BFF
        |
        v
Azure API Management
        |
        v
Backend APIs</span></code></pre><h1><span>15. Conclusion</span></h1><p><span>The BFF implementation moves APIM subscription-key handling away from the browser and into the server-side Next.js application.</span></p><p><span>The implementation separates the responsibilities of:</span></p><ul><li><p><span>Frontend development.</span></p></li><li><p><span>Backend API communication.</span></p></li><li><p><span>Secret management.</span></p></li><li><p><span>Application build.</span></p></li><li><p><span>Deployment automation.</span></p></li></ul><p><span>The reusable CI/CD approach uses a common Azure DevOps YAML build pipeline and environment-specific Classic Release stages.</span></p><p><span>The troubleshooting experience also highlighted the importance of validating the complete Next.js standalone runtime package before deployment, particularly when hosting Next.js through Windows App Service and IISNode.</span></p><p><strong><span>Key recommendation:</span></strong><span> Establish this implementation as a reusable baseline for other Next.js services, but validate the standalone package and application startup for each Next.js version and hosting configuration before adopting it in production.</span></p><!--EndFragment-->
</body>
</html>