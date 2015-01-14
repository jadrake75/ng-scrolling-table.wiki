Below is a summary of the design thoughts on supporting editable content in the table.

Goals
  * Leverage concepts from HTML-5
  * Provide simple "no code necessary" manipulation of simple model values (starting with string values)
  * Use declarations to drive editing.
  * Ability to use a declarative opt-out of editing a cell
  * Ability to user a declarative reference to a custom cell editor

Design Thoughts
  * Use the contenteditable="true" attribute to declare a table is editable.  Already, the table headers will disallow inplace editing of header titles.
  * Support contenteditable="false" on a cell to disable editing of that cell (either programmatically or declaratively)
  * Provide a cell-editor attribute that can have a name that will correspond to the cell-editors element.  This might look like the following:

     &lt;cell-editors>

       &lt;cell-editor name="dateeditor" templateUrl="/views/templates/date-editor.html">&lt;/cell-editor>

     &lt;/cell-editor>

       &lt;table ng-scrolling-table contenteditable="true"&gt;

       &lt;thead>

         &lt;tr>&lt;th>Purchase Date&lt;/th>&lt;/tr>

       &lt;/thead>

       &lt;tbody>

         &lt;tr>&lt;td cell-editor="dateeditor">{{formatDate(model.purchased)}}&lt;/td>&lt;/tr>

       &lt;/tbody>

      &lt;/table&gt;

