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

		<cell-editors>
			<cell-editor name="datepicker" templateUrl="/templates/datepicker.xhtml"></cell-editor>
		</cell-editor>
		<table ng-scrolling-table contenteditable="true">
			<thead>
				<tr>
					<th>Purchased</th>
					<th>Price</th>
				</tr>
			</thead>
			<tbody>
				<tr ng-repeat="item in data">
					<td cell-editor="datepicker">{{formatDate(item.purchased)}}</td>
					<td contenteditable="false">{{item.price}}</td>
				</tr>
			</tbody>
		</table>