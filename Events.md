### Event system

#### Rows

```ruby
# residues
@msa.on "residue:click", (data) ->
@msa.on "residue:mouseover", (data) ->
@msa.on "residue:mouseout", (data) ->
```
data consists of

```ruby
colPos: 
rowPos:
container: div container of the event
```

#### Rows

```ruby
# rows (click done by the label)
@msa.on "row:click", (data) ->
@msa.on "row:mouseover", (data) ->
@msa.on "row:mouseout", (data) ->
```

#### Columns

```ruby
# click done by the
@msa.on "column:click", (data) ->
@msa.on "column:mouseover", (data) ->
@msa.on "column:mouseout", (data) ->
```

#### Sequence events

```ruby
@msa.on "seq:add" # data = sequence object
```

#### Further events

```ruby
@msa.on "redraw"
```