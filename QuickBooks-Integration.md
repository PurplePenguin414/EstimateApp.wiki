
# OAuth2

A full OAuth2 connection to the QuickBooks Online API with **automatic token refresh**. This was tested: exactly one refresh call fires when a token is about to expire, and none when it is not.

# Line item classification

Based on QuickBooks' own Item Type:

- Inventory or NonInventory: **material**
- Service: **labor or other**
- Anything ambiguous defaults to the net-30 bucket, so a doubtful item can never wrongly demand payment upfront.

# Production approval

Real API access needs Intuit's full "Production" approval: App Details plus a compliance questionnaire (host domain, launch, connect and disconnect URLs, hosting IP, and a privacy policy and EULA). The app serves real privacy-policy and EULA pages because Intuit requires actual URLs, and it implements a genuine **disconnect webhook route**.

# A subscription limit you may hit

The lowest QuickBooks tier (Solopreneur) turned out too limited to support Estimates or typed Items through the API. The options were to upgrade QuickBooks or work around it. The PDF upload path exists for exactly this. See [[PDF Upload Import|PDF-Upload-Import]].
