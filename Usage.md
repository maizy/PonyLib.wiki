## Command line tools

    cd ponylib
    bin/activate
    src/manage.py COMMAND [OPTIONS ...]

## Commands

<table>
<thead>
<tr>
<th>Command syntax</th>
<th>Description</th>
</tr>
</thead>

<tbody>

<tr>
<td>
<tt>manage.py <b>pl_scan</b> path/to/lib/root</tt>
</td>
<td>Add books from dir to library. All added book are automatically indexed.</td>
</tr>

<tr>
<td>
<tt>manage.py <b>pl_drop_index</b></tt>
</td>
<td>Drop all search index. This cannot be undone.</td>
</tr>

<tr>
<td>
<tt>manage.py <b>pl_rebuild_index</b></tt>
</td>
<td>Rebuild search index.</td>
</tr>

<tr>
<td>
<tt>manage.py <b>pl_build_index</b></tt>
</td>
<td>Build search index (for not indexed books only).</td>
</tr>


</tbody>
</table>