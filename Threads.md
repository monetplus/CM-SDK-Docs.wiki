# <a name="Threads">Threads</a>

Most of the CM SDK work is slow (in terms of threads) or contains communication to remote servers. To improve user experience of integrating application, operating systems are recommending (or enforcing) these task not to run on a main (UI) thread - work have to be done on a background thread. Therefore, these methods are designed with callbacks for returning results. Callbacks contain means for passing successful and error result back to application.

Both Android and iOS version of CM SDK manages what thread will be used for particular part of code. CM SDK will switch to background thread to do the slow task and switch back to main thread before calling result callback.