**Latest Changelogs**

Changelogs :

23/03/2025
* Upstream kernel to 5.10.234
* Reduce lagging while using youtube pip
* Switch to lineage libperfmgr
* Fix Fingerprint On Display (FOD)
* Switch to AIDL Light Transsion hal
* Move swap into fstab
* Build BesLoudness

25/02/2025
* Drop unused engineer mode permission
* Drop boostfwk
* Drop RIL power saving and memory tweak
* Change dalvik vm heap value to match stock

14/02/2025
* Drop vendor boot from Rom packages since we start rolling out user build, so vendor boot will be separate from rom and build as user debug, this help people that want to change rom able to flash custom kernel like Mahiru to get acces to root with KSU easily
* Drop speed profiles services
* Add more dalvik tweaks and etc
* Add RIL power saving tweaks to reduce battery drain
* Re-Configure Architectures
* Fix screen record lag
* Enable blur effect for custom rom that support this feature
* Drop vendor boot image temporarily (it will be separate from rom so make sure you flash vendor boot first before do custom rom)
* Don't include Audio Fx on custom rom based on lineage
* Implement undervolt CPU while idle mode

06/02/2025
* Drop EngineerMode
* Drop Audio DTS
* Fix Keyguard bottom
* Set appropriate dalvik props for 8GB ram device
* Drop Smooth Display
* Set 5 rows in the QuickSettings
* Change default governor to schedutil for better experience
* Optimize native executables for Cortex-A55 CPU
* Add Dolby Atmos
* Set default navigation bar use gestures
* Etc

20/01/2025
* Fix Audio DAC
* Fix Offline Charger
* Set Default Volume use value stock XOS
* Fix GPS
* rework Configs Display
* Screen Record Max To 120FPS
* Lock game to Max 120FPS
* Add Performance Android Go tuning

24/12/2024
* Switch to Pixel Thermal
* Fix Vibrator
* Fix Media Codec 
* HDR Support On
* Enable Zram, etc
* Selinux Enforcing

23/07/2024
* Switch system, system_ext and product to ext4 on non-gms builds
* Add ext4 file system to product and system_ext
* Uprev graphics composer version
* Move path declaration into device.mk
* Set setup-makefiles.sh as executable
* Add a script to reorder blobs list
* Reserve additional space on system/system_ext/product
* Fix OTA post-install file system types
* Add config_wallpaperMaxScale
* vibrator: Only handle actually supported effects
* overlay: Enable auto-power-save modes



21/07/2024
* Drop MTK audiopreprocessing
* sepolicy: Address system_suspend kernel wakelock denials
* Disable serial console notification
* Disable client composition cache
* Move system.prop logging
* Switch to new AIDL memtrack HAL
* Reboot to recovery if init fails
* Migrate to AIDL ClearKey DRM HAL
* Add libcamera_metadata shim for stripping out system camera cap
* Build missing libraries for 14 QPR3
* Fix audio on QPR3 with alsa audio
* Structure partitions in fstab.mt6893
* configs: Add biometrics fingerprint
* Clean-up main platform init script
* Unify connectivity init scripts
* Remove InCallService
* sepolicy: Address radio vodata property denial
* sepolicy: Silence vendor_init neverallow
* sepolicy: Address ro.vendor.qti.va_aosp.support prop denials
* sepolicy: Address property denials
* Build AIDL power stats
* Compile missing lib for ldac
* Build android.hardware.audio.sounddose-vendor-impl
* Declare graphics allocator
* Build missing C2 media codecs
* Include device FCM from vendor/lineage
* Switch to skiaglthreaded renderthread backend
* Disable connsys core dumping
