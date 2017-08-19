You can sign your Plugin using a code-signing certificate. That way Intercept will only load Plugins that are signed with a certificate that matches the root certificate that you deposit in your PBO.
So the PBO will be protected against changes by a bisign and your Intercept Plugin will be protected by the certificate inside that PBO.

To create your Certificate you need MakeCert, pvk2pfx and signTool from Microsoft. These are included in the Windows SDK.
#TODO find easier way to obtain these

First you have to create the CA certificate. It consists of a private key and a public certificate. You have to keep the private key private, that is what's needed to sign your binaries. The certificate will later be placed in your PBO.

`makecert -r -pe -n "CN=<Your Name for the Certificate>" -ss CA -sr CurrentUser -a sha256 -cy authority -sky signature -sv InterceptSignTestCA.pvk InterceptSignTestCA.cer`

Now you have your CA certificate. The Format of the `InterceptSignTestCA.cer` is not usable for the PBO though. You first have to convert it to a usable format. To do that double-click your `InterceptSignTestCA.cer` file. Now go to `Details` and `Copy to file...`. Here you export your certificate as `base-64-encoded X.509` and that is the file you will put in your PBO.


Now we can create the certificate that is used to sign your code:
`makecert -pe -n "CN=<Your Name for the Certificate>" -a sha256 -cy end  -sky signature -ic InterceptSignTestCA.cer -iv InterceptSignTestCA.pvk -sv InterceptSignTestCodeSignCert.pvk InterceptSignTestCodeSignCert.cer`

Now we have to convert that into a usable format for SignTool.

`pvk2pfx -pvk InterceptSignTestCodeSignCert.pvk -spc InterceptSignTestCodeSignCert.cer -pfx InterceptSignTestCodeSignCert.pfx`

Now you have everything ready to sign your binary. You can reuse your `CodeSignCert.pfx` as often as you want.

Let's sign your Plugin:

`signtool sign /v /f InterceptSignTestCodeSignCert.pfx  /t http://timestamp.comodoca.com/authenticode myInterceptPlugin.dll`

Now your Plugin is signed and your certificate is ready. Next step is to tell Intercept to use your certificate and verify your file.

To do that add a `certificate` entry next to your `pluginName` entry in your PBO's config.cpp.
The certificate entry is the path to the base-64-encoded `InterceptSignTestCA.cer` you created earlier.

A example config might look like this:
```
class Intercept {
	class interceptTest {
		class interceptTest {
			pluginName = "interceptTest";
			certificate = "\tfar_perf\InterceptSignTestCA.crt";
		};
	};
};
```
