## Subwallet Extensions
Subwallet is forked from polkadot-js/extension. We aim add many features but can rebase polkadot origin anytime.

## Main Concept
![Main Concept](./images/ExtensionConcept.png)
Extension is compiled from folder `packages/extension-koni`
- **Background environment**: Background environment is compiled from `packages/extension-koni/src/background.ts`. 
  - Background is use to handle message from Extensions pages and Chrome tabs via Chrome API Message Passing.
  - Save all state to store and persist to chrome storage.
  - Run cronjob.
- **Extensions**: Is frontend and page of extension:
  - popup.html: Frontend page open when click to extension icon in browser.
  - portfolio.html: Frontend to display more complicated view.
- **Inject Scripts**: Inject script into chrome tabs.

All data request must be call and handle by in background. Extension Pages and Inject Scripts use data from background environment and not call API directly.  

## Development Guild
- Setup environment
- Add API
- Add Store
- Develop UI