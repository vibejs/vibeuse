---
'@usevibejs/use': patch
---

Keep stored data that useStorage cannot read: after a failed read, nothing is saved until reset() or remove(). A failure without onError is logged. With flush 'pre' or 'post', a change is also saved when its scope stops or its key changes right after it. useDark treats an invalid stored preference as none.
