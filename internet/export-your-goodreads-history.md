# Export Your Goodreads History

It has been a long time since Goodreads has issued new API keys. They have since
[retired the
API](https://www.reddit.com/r/books/comments/kcc4i2/goodreads_plans_to_retire_api_access_disables/)
and it sounds like they are revoking existing keys that appear inactive. This
seemed like it was going to hinder my ability to ingest my reading history into
[my own bookshelf page](https://still.visualmode.dev/books). Fortunately, they
have an Import/Export page that allows you to download a CSV.

Assuming you are signed in to the web app version of Goodreads, go to _My Books_
and then find the _Import and Export_ link under _Tools_ in the sidebar. At the
top of the page under the _Export_ heading is an _Export Library_ button. This
kicks off a background job that compiles your reading library (read, in
progress, TBR, etc.) into a CSV.

If your library is large, this could take a few minutes. At a few hundred books,
mine was pretty quick. This then appears as a link below the _Export Library_
button. Clicking that link downloads the CSV.

That's what I used as a starting point for building out and storing my own
digital library.
