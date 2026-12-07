## 🔑 Entitlements

### filesystem

### mobiletimerd

> `/System/Library/PrivateFrameworks/MobileTimer.framework/Executables/mobiletimerd`

```diff

 	<true/>
 	<key>com.apple.private.activitykit.unboundedActivityRequester</key>
 	<true/>
+	<key>com.apple.private.appintents.connection</key>
+	<true/>
 	<key>com.apple.private.biome.read-write</key>
 	<array>
 		<string>Alarm</string>

```
### systemkeychain

> `/usr/sbin/systemkeychain`

```diff

 <dict>
 	<key>com.apple.private.security.storage.SystemKeychain</key>
 	<true/>
+	<key>com.apple.private.securityd.keychain-master-key-extraction</key>
+	<true/>
 </dict>
 </plist>
 

```


