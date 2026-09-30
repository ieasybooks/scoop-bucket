# ieasybooks Scoop bucket

Private staging repository. These commands will work once this bucket and the CLI releases are public.

Install Faqieh on Windows (x64 or ARM64):

```powershell
scoop bucket add ieasybooks https://github.com/ieasybooks/scoop-bucket
scoop install ieasybooks/faqieh
```

Update with `scoop update; scoop update faqieh`.

Faqieh's release workflow updates its manifest and checksums automatically. Edit the generator in [faqieh-cli](https://github.com/ieasybooks/faqieh-cli), not the generated manifest.
