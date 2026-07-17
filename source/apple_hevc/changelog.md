
**<span style="color:#56adda">0.0.2</span>**
- Fix thread race: only call mimetypes.init() once (concurrent library scanner threads could see guess_type() return None for valid files, silently skipping them)
- Release the previously committed error-handling fix for the file test crashing on failed probes (AttributeError on NoneType)

**<span style="color:#56adda">0.0.1</span>**
- initial version
