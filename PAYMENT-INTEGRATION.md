# Dono — hosted General Seva checkout

Open pay.html to select an amount, then navigate to the approved temple website. The existing donation backend creates the order, verifies the capture, records it and issues an acknowledgement. The UPI-first option asks Razorpay Standard Checkout to highlight UPI; supported desktop devices receive a provider QR, supported mobile browsers can launch UPI apps. No independent QR API or raw UPI URI is used.

## SketchwareX (Java, on button click)
```java
android.content.Intent i = new android.content.Intent(android.content.Intent.ACTION_VIEW,
 android.net.Uri.parse("https://www.srisriradhakrishnachandra.online/donate?amount=101&method=upi"));
i.addCategory(android.content.Intent.CATEGORY_BROWSABLE);
try { startActivity(i); } catch (android.content.ActivityNotFoundException ex) {
 android.widget.Toast.makeText(getApplicationContext(), "Please install a supported browser", android.widget.Toast.LENGTH_LONG).show();
}
```

For an embedded app, intercept only the exact HTTPS host www.srisriradhakrishnachandra.online and path /donate, launch it externally using the same code, and keep normal navigation in WebView. Never pass an arbitrary intent URI to startActivity. Native inline checkout requires official Razorpay Android SDK and approved app registration. Browser return is not proof of payment; use the hosted server-confirmed acknowledgement.

Existing category pages are unchanged, and their legacy QR and direct app shortcuts are not part of this verified hosted flow. Earmarked categories require explicit merchant/accounting confirmation before routing to the ledger. A real-device UPI intent, QR scan and captured payment test remain required. No secrets are present in this repo.