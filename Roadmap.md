This will become a list of issues/enhancements.

<table>
<tr>
  <th>Feature</th>
  <th>Notes</th>
  <th>Scheduled for</th>
</tr>
<tr>
  <td>Logging control</td>
  <td>Suppression of logging by level.  Complete takeover of Yesod's logging in
      order to make all logging of a standard format for easy analysis.</td>
  <td>1.1</td>
</tr>
<tr>
  <td>Duplication of primary key</td>
  <td>I think this is done, but review all relevant code to ensure that
      we do something sensible in the face of duplicate primary keys.
      Similarly, we can store the primary key fields and check that they
      haven't changed on startup, which would indicate a change in the data-source
      specification.
      Also check that the referenced source <i>does</i> have a non-null primary key.</td>
  <td>1.0</td>
</tr>
<tr>
  <td>Split-mode operation</td>
  <td>normal operation/running: simple HTML + browser;  administration:  will
    need something more sophisticated such as client side Javascript, most
    likely via one of the Haskell-to-JS projects.</td>
  <td>1.1</td>
</tr>
<tr>
  <td>Security Model</td>
  <td>Role-based, configurable, hierarchical write rights to data.</td>
  <td>1.1</td>
</tr>
<tr>
  <td>Partial card ordering</td>
  <td>To impose learning of basic material before more derived or advanced
      material is presented, as <a href="https://ankiweb.net/shared/info/699486759">Anki</a>
      and <a href="http://sfondilias.com/publications/calculus1987.pdf">this</a>.</td>
  <td>1.1</td>
</tr>
<tr>
  <td>Undo and re-do</td>
  <td>The obvious way is to use the back- and fore- buttons, and this means keeping a sequence
      counter in the session.</td>
  <td>1.1</td>
</tr>
<tr>
  <td>Security</td>
  <td>whitelist of tags with whitelist of attributes to pass.  Greylist of tags to elide.
      <a href="https://github.com/peerlibrary/peerlibrary/issues/558">Get the whitelist</a>.</td>
  <td>1.1</td>
</tr>
<tr>
  <td>Security; CSRF</td>
  <td><a href="https://github.com/pillarjs/understanding-csrf">this</a> and
      <a href="https://www.owasp.org/index.php/Cross-Site_Request_Forgery_%28CSRF%29_Prevention_Cheat_Sheet">this</a>.</td>
  <td>1.2</td>
</tr>
<tr>
  <td>Security; HPKP</td>
  <td><a href="http://www.theregister.co.uk/2016/03/24/see_a_pin_and_pick_it_up_for_the_sake_of_security/">this</a>.</td>
  <td>1.2</td>
</tr>
<tr>
  <td>Notation for drilling into indirect data.</td>
  <td>For example, for questions with multiple answers, we need a notation that
      can refer to arbitrary other tables, with some concept of iterable or
      repeatable segments of XHTML.</td>
  <td>1.5</td>
</tr>
<tr>
  <td>Question deduplication.</td>
  <td>Detection of duplicate questions.  This must consider both note data and
      views, since for example two question data could be distinct;  e.g.,
      "copy" as a verb and as a noun;  provided that they are distinguished by
      colour or annotation, they are distinct.</td>
  <td>1.5</td>
</tr>
<tr>
  <td>Recursion limit</td>
  <td>It will be possible to refer to a segment of XHTML and to pass parameters
      thereto.  Such indirection must be limited.</td>
  <td>1.5</td>
</tr>
<tr>
  <td>Research feature</td>
  <td><a href="http://www.nifdi.org/resources/free-downloads/suggested-reading/white-papers-by-zig/900-student-program-alignment-and-teaching-to-mastery-by-siegfried-engelmann/file">this</a></td>
  <td>1.5</td>
</tr>
<tr>
  <td>Debug/info.</td>
  <td>Mode checks attributes: [optional missing] [optional present] [unknown-present].
      I no longer know what this means.</td>
  <td>1.5</td>
</tr>
</table>