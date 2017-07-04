__中文版在下面。__

The binary distribution of Locale Emulator is shipped with a signature starting from version 2.3.1.1. The signature can help you determine whether the file you downloaded has been modified by someone else without authorization.

## To check the signature, follow these steps

1. Right click on a signed executable or library file (a list of signed files is at the end of this article)
2. Click “Properties” in the context menu.
3. Switch to “Digital Signatures” tab.
4. Select the only item in the Signature list, then click “Details”.
5. Verify the signature status. A good signature will reports “`This digital signature is OK.`” **DO NOT** trust the file if it says anything else.
6. Verify the signer information. The correct info is at the end of this article.

## Signed files

**Note:** The binary package DOES NOT contains `LECommonLibrary.dll` and `LEContextMenuHandler.dll`. They will be extracted during installation by `LEInstaller.exe`. Do not trust the package if it contains the two files.

* `LEGUI.exe`
* `LEInstaller.exe`
* `LEProc.exe`
* `LEUpdater.exe`
* `LoaderDll.dll`
* `LocaleEmulator.dll`

## Correct signer information

* Name: `Open Source Developer, Pengfei Xu`
* Email: `xupaddy@gmail.com`
* Issued by: `Certum Code Signing CA SHA2`

---------------------------------------

从 2.3.1.1 版本开始， Locale Emulator 的可执行文件和库文件上带有一个签名证书。此签名可以帮助您判断您下载到的程序是否被第三人修改过。

## 校验签名的步骤

1. 右键点击含有签名的文件（文件列表在本文结尾）
2. 点击快捷菜单中的 “属性”。
3. 切换到 “数字签名” 选项卡。
4. 选定列表中的唯一项，点击 “详细信息”。
5. 检查签名状态。正常的签名会显示 “此数字签名正常”。如果状态不正常，请**不要信任**你下载的包。
6. 检查签名人信息。正确的信息在本文末尾。

## 含有签名的文件

**注意：** Locale Emulator 的二进制包中**不含** `LECommonLibrary.dll` 和 `LEContextMenuHandler.dll` 文件。`LEInstaller.exe` 会在安装过程中自动释放这两个文件。如果你下载到的包中有这两个文件，请不要信任它。

* `LEGUI.exe`
* `LEInstaller.exe`
* `LEProc.exe`
* `LEUpdater.exe`
* `LoaderDll.dll`
* `LocaleEmulator.dll`

## 正确的签名人信息

* 名称：`Open Source Developer, Pengfei Xu`
* 电子邮件：`xupaddy@gmail.com`
* 颁发者：`Certum Code Signing CA SHA2`
