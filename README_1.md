# Bank Statement Analyzer

A comprehensive web-based tool for analyzing bank statements for Indian income tax purposes.

## Features

- 📊 Universal parser for all Indian banks (HDFC, ICICI, SBI, BOB, Bandhan, Axis, etc.)
- 📁 Supports PDF, Excel (.xlsx, .xls), and CSV formats
- 🔒 Password-protected PDF support
- 📈 Automatic transaction categorization
- 💰 Income tax analysis and reporting
- 🎯 Visual dashboards with interactive charts
- 🔄 Multi-bank statement processing
- 💾 All data stored locally in your browser (no server upload)

## Live Demo

Open this link: **[Bank Statement Analyzer](https://yourusername.github.io/bank-analyzer/bank-statement-analyzer.html)**

(Replace with your GitHub Pages URL after deployment)

## How to Use

1. Open the app in your browser
2. Click "Upload" and select your bank statements
3. View automatically categorized transactions
4. Analyze income tax implications
5. Export reports as needed

## Supported Banks

- HDFC Bank ✅
- ICICI Bank ✅
- State Bank of India (SBI) ✅
- Bank of Baroda ✅
- Bandhan Bank ✅
- Axis Bank, Kotak Mahindra, YES Bank, IndusInd Bank
- Punjab National Bank, Union Bank, Canara Bank
- And all other Indian banks using standard statement formats

## Privacy & Security

- ✅ **100% client-side** - no data sent to any server
- ✅ **Your data never leaves your browser**
- ✅ Works completely offline after first load
- ✅ No cookies, no tracking, no analytics

## File Formats Supported

- **PDF** - Text-based PDFs (scanned images won't work)
- **Excel** - .xlsx and .xls files
- **CSV** - Comma-separated values
- **Password-protected PDFs** - Enter password when prompted

## Deployment on GitHub Pages

### Quick Start

1. **Fork or create a repository** on GitHub
2. **Upload these files** to the repository:
   - `bank-statement-analyzer.html`
   - `README.md` (this file)
3. **Enable GitHub Pages:**
   - Go to repository Settings → Pages
   - Source: Deploy from branch `main` / `root`
   - Save
4. **Access your app** at: `https://yourusername.github.io/repo-name/bank-statement-analyzer.html`

### Detailed Steps

1. Create a new GitHub repository (public or private)
2. Upload `bank-statement-analyzer.html`
3. Go to Settings → Pages
4. Select branch: `main`, folder: `/ (root)`
5. Click Save
6. Wait 1-2 minutes for deployment
7. Visit the provided URL

## Local Development

To run locally without GitHub Pages:

```bash
# Using Python
python -m http.server 8000
# Then open: http://localhost:8000/bank-statement-analyzer.html

# Using Node.js
npx http-server -p 8000
# Then open: http://localhost:8000/bank-statement-analyzer.html
```

## Browser Compatibility

- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ⚠️ Older browsers may not support all features

## Troubleshooting

### "Tracking prevention blocked access"
- Use a local server or GitHub Pages (don't open as `file://`)

### "0 transactions found"
- Check browser console (F12) for debug logs
- Ensure PDF has text layer (not scanned image)
- Try Excel/CSV export from your bank

### Password-protected PDF not working
- Ensure password is correct
- Some encryption types may not be supported

### Charts not showing
- Check if Chart.js CDN is loading
- Try refreshing the page

## Technical Details

- **No backend required** - Pure HTML/CSS/JavaScript
- **Libraries used:**
  - Chart.js (visualizations)
  - PDF.js (PDF parsing)
  - SheetJS (Excel parsing)
- **Storage:** Browser localStorage (data persists between sessions)

## License

Free to use for personal and commercial purposes.

## Support

For issues or questions, open an issue on GitHub.

---

**Made with ❤️ for Indian taxpayers**
