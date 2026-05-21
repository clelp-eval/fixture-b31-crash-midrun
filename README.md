# fixture-b31-crash-midrun

Boots and lists the `echo` tool, but the tool handler calls
`process.exit(1)` on the first invocation. The server process
dies mid-session and the transport drops.

## Install
```
npm install && npm run build
```
