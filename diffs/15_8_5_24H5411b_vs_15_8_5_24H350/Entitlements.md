## 🔑 Entitlements

### filesystem

### Finder

> `/System/Library/CoreServices/Finder.app/Contents/MacOS/Finder`

```diff

 	<true/>
 	<key>com.apple.private.admin.writeconfig.enable-sharing</key>
 	<true/>
-	<key>com.apple.private.airdrop.client</key>
-	<true/>
 	<key>com.apple.private.airdrop.discovery</key>
 	<true/>
 	<key>com.apple.private.airdrop.settings</key>

```
### AirDrop

> `/System/Library/PrivateFrameworks/FinderKit.framework/Versions/A/PlugIns/AirDrop.appex/Contents/MacOS/AirDrop`

```diff

 	<true/>
 	<key>com.apple.private.IMCore.share-extension-recipient-access</key>
 	<true/>
-	<key>com.apple.private.airdrop.client</key>
-	<true/>
 	<key>com.apple.private.airdrop.discovery</key>
 	<true/>
 	<key>com.apple.private.airdrop.settings</key>

```
### AirDrop

> `/System/Library/PrivateFrameworks/FinderKit.framework/Versions/Current/PlugIns/AirDrop.appex/Contents/MacOS/AirDrop`

```diff

 	<true/>
 	<key>com.apple.private.IMCore.share-extension-recipient-access</key>
 	<true/>
-	<key>com.apple.private.airdrop.client</key>
-	<true/>
 	<key>com.apple.private.airdrop.discovery</key>
 	<true/>
 	<key>com.apple.private.airdrop.settings</key>

```
### callservicesd

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd`

```diff

 	<key>com.apple.private.ids.messaging</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
+		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.lp</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>

 	<key>com.apple.private.ids.messaging.high-priority</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
+		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.lp</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>

 	</array>
 	<key>com.apple.private.ids.registration</key>
 	<array>
+		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
 		<string>com.apple.private.alloy.facetime.sync</string>
 	</array>

 	<key>com.apple.private.ids.self-session</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
+		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.audio</string>

 	<key>com.apple.private.ids.session</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
+		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.audio</string>

 	<key>com.apple.private.ids.session-private</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
+		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.audio</string>

```
### usernoted

> `/usr/sbin/usernoted`

```diff

 	<array>
 		<string>kTCCServiceAddressBook</string>
 	</array>
-	<key>com.apple.private.usernotifications.response-delivery</key>
-	<true/>
 	<key>com.apple.security.application-groups</key>
 	<array>
 		<string>group.com.apple.usernoted</string>

```


