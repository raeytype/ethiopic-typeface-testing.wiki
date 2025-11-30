# For All PowerShell Versions

For any version of `PowerShell` you will need to set the `GeezMono` font as the default font (which must be installed before launching PowerShell). This page provides the details for configuring the default font for `PowerShell` versions 6 and later, as well as for earlier versions.

To view UTF-8 encoded content in PowerShell, the method depends on whether you are using Windows PowerShell (version 5.1 and earlier) or PowerShell (Core) (version 6 and later). 

It is recommended, but not required, that you update to the latest version of PowerShell before proceeding to have the simplest experience.

To check your PowerShell version execute within the shell:

    echo $PSVersionTable

The output will indicate a number like `5.1` or `7.6`, etc.

# Updating PowerShell

The recommended approach for updating `PowerSehll` is at the shell command line as per:

    winget install --id Microsoft.PowerShell --source winget

Full details and other installation options, are given in this [Microsoft help page](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows)

Once installed, your earlier version of `PowerShell` will remain.  Be sure to launch `PowerShell 7` specifically:

<img width="968" height="333" alt="PowerShell-StartMenu-Search" src="https://github.com/user-attachments/assets/0949aee8-d6c2-4876-84f3-2df5ac415acc" />





# Using PowerShell version 5.1 and later:


## Font Configuration


1) Click the PowerShell `v` menu next to a tab and select `Settings`:

<img width="775" height="420" alt="PowerShell7-Settings" src="https://github.com/user-attachments/assets/d24af67d-0ede-42da-9aa8-208332c2b19b" />

2) Next, click `Defaults` and then `Appearance`:

<img width="1480" height="920" alt="PowerShell7-Settings-Appearance" src="https://github.com/user-attachments/assets/f8bfa77f-f387-4811-a271-8c6828893a35" />

3) Under the `Text` section, look for `Font face` and and typin in the `GeezMono` font:

<img width="1478" height="1870" alt="PowerShell7-Settings-Appearance-Text" src="https://github.com/user-attachments/assets/45fd38be-126a-48d8-bcb2-544611ec3900" />

4) Click Save.


## Viewing Unicode Files

PowerShell (Core) defaults to UTF-8 encoding. Therefore, when you use cmdlets like `Get-Content` to read a file .




# Using PowerShell version 5.1 and earlier:

## Font Configuration

1) Click the PowerShell icon in the upper-right corner of the shell window and select `Properties`.

<img width="800" height="577" alt="PowerShell-Properties" src="https://github.com/user-attachments/assets/a80bc44a-4c18-427a-b450-bdfdab77bb70" />

2) From the dialog that appears, click the `Font` tab, and select the `GeezMono` font from the `Font` menu:

<img width="800" height="962" alt="PowerShell-Properties-Fonts2" src="https://github.com/user-attachments/assets/ca5722c9-3919-489b-a194-02a656bbb872" />

3) Click OK.


## Viewing Unicode Files

Windows PowerShell does not default to UTF-8 and may misinterpret UTF-8 encoded files without a BOM, often defaulting to the system's legacy ANSI codepage. To correctly view UTF-8 content: Specify Encoding when Reading Files.
When using Get-Content to read a file that you know is UTF-8 encoded, explicitly specify the encoding:
Code

    Get-Content -Path "your_file.txt" -Encoding UTF8


<img width="1229" height="865" alt="PowerShell-Unicode" src="https://github.com/user-attachments/assets/e3097bf2-7751-47bf-b8b1-e3bdfd3f0d95" />


If the file has a BOM, UTF8 is usually sufficient. If it's a BOM-less UTF-8 file, you might also use UTF8NoBOM in PowerShell 7.4+.

### Ensure Console Output Encoding is UTF-8:

To ensure that the PowerShell console itself displays UTF-8 characters correctly, you need to set the console's input and output encodings. This is particularly important when dealing with non-ASCII characters or when interacting with external programs that use UTF-8. You can add the following to your PowerShell profile ($PROFILE) for a persistent change:
Code

    $OutputEncoding = [console]::InputEncoding = [console]::OutputEncoding = New-Object System.Text.UTF8Encoding

### Set Default Encoding for Cmdlets (Optional).

If you want cmdlets that support the -Encoding parameter to default to UTF-8 in Windows PowerShell, you can add this to your $PROFILE:
Code

    $PSDefaultParameterValues['*:Encoding'] = 'utf8'

Be aware that this will affect all cmdlets with an -Encoding parameter unless explicitly overridden. This will typically result in UTF-8 files with a BOM being created
