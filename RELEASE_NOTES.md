# MetaClean v1.0.2

- The inspector compares GPS entries detected at the last scan with those detected after cleaning and verification.
- A GPS-only cleanup of a synthetic JPEG in Windows Sandbox went from eight detected entries to zero. The cleaned copy retained its Artist tag, and the original was unchanged byte for byte.
- PDF metadata edits may remain recoverable because ExifTool writes them incrementally. A clean metadata scan does not prove secure PDF sanitization.

The portable release package includes ExifTool 13.59 and its support files; keep the extracted folder together. Microsoft Edge WebView2 Runtime is required separately.
