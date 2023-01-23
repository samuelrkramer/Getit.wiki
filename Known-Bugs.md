If you are a potential employer, please stop reading now.

Or don't, since I'm not sure I'm trying to hide this.


***

* ~Going from the edit post form directly to the create post form does not de-populate the form from the post previously being edited.~
  * **Now it clears the form when going to the new post page, and even re-populates everything from the post being edited if you go back.**
* ~Editing a post (and probably everything else too) doesn't update the `updated_at` column. I might never use that but I still want it working.~
  * **Don't invoke the `datetime.now()` and it won't use the same time the server was started each time.**
* ~Can't make comment form disappear... *yet*~
  * **The function that did this was getting passed improperly as a prop, and just evaluating out to `true` instead of being the function**
* ~Comments on posts without comments end up going to post #1 instead of the right post.~
  * **lol it was the exact same bug as the one above this, just that `true` was getting typecast to 1 when it needed an integer.**
* ~Production doesn't work at all because of security issues on the `/api/posts` route?~
  * **Got rid of one single character. It was a slash.**
* ~Changing login state (logging in or logging out) doesn't reset the display of that user's votes. I don't know if there's any good way to do this, Reddit doesn't use React so they just refresh the whole thing.~
  * ~explore sending another API call when sessionuser changes~
  * **It was even easier. just reset the vote state when sessionuser changes. https://github.com/samuelrkramer/Getit/pull/54**
  * Nope, this is still a bug when logging in. All my fix did was use/ignore the myVote in the store, but I need to repopulate that when sessionuser changes.