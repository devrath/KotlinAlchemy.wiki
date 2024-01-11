# 🚨 `Important Difference`
* Cancelling a co-routine involves stopping all the suspending functions and its children.
* If we cancel an entire coroutine via root, You cannot restart it 
* If we cancel only the children, We can re-start the co-routine again.

