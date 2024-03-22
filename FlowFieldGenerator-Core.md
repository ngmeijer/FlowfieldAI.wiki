With `GenerateGrid()`, a simple 2D grid is created, which consists of rows and columns of `FlowVectors`. This is only done in `Start()`, or when I manually want to recalculate the grid. After generating all the cells, it loops over them again to figure out what cells are neighbours of eachother. This is necessary to enable the pathfinding find what cell it should investigate next.

```csharp
    private void GenerateGrid()
    {
        Vector2 size = new Vector2(_cellSize, _cellSize);
        Vector2 innerOffset = new Vector2(_cellInnerOffset * size.x, _cellInnerOffset * size.y);
        
        //Nested loop to generate a grid on 2 axis's (not complicated but essential), with cells of specified size with an offset.
        for (float x = 0; x < _gridSize.x; x += _cellSize)
        {
            for (float y = 0; y < _gridSize.y; y += _cellSize)
            {
                Vector2 position = new Vector2(x * _cellSize + (_cellSize / 2), y * _cellSize + (_cellSize / 2));
                Vector2Int index = new Vector2Int((int)x, (int)y);
                FlowVector newVector = Instantiate(_flowVectorPrefab, this.transform);
                newVector.transform.name = $"Cell {index}";
                
                int cost = CheckCellTraversability(position, size - innerOffset);
                if (cost != UNTRAVERSABLE)
                    _passableCells.Add(newVector);
                
                newVector.Initialize(index, position, size, cost);
                _cellsInGrid.Add(index, newVector);
            }
        }

        foreach (var cell in _cellsInGrid)
        {
            GetNeighboursForCell(cell.Value);
        }
    }
```

With `CheckCellTraversability()`, it performs a collision check to see if any type of colliders intersect with the cell. This makes it easy to place walls or other types of obstacles wherever you want, to design a detailed level.

```csharp
    private int CheckCellTraversability(Vector2 position, Vector2 pOffsettedSize)
    {
        ContactFilter2D newFilter = new();
        newFilter.NoFilter();

        List<Collider2D> collisions = new();

        int count = Physics2D.OverlapBox(position, pOffsettedSize, 0f, newFilter, collisions);
        if (count != 0)
        {
            foreach (Collider2D foundCollider in collisions)
            {
                if (foundCollider.CompareTag("Cell"))
                    continue;
                if (foundCollider.CompareTag("Agent"))
                    continue;
                return UNTRAVERSABLE;
            }
        }
        
        return int.MaxValue;
    }
```

Tries to get the cell from the dictionary of cells, in 8 directions, so diagonal as well.
```csharp
    private void GetNeighboursForCell(FlowVector pCell)
    {
        Vector2 currentCellIndex = pCell.Index;
        GetNeighbour(new Vector2(currentCellIndex.x, currentCellIndex.y + 1), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x + 1, currentCellIndex.y + 1), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x + 1, currentCellIndex.y), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x + 1, currentCellIndex.y - 1), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x, currentCellIndex.y - 1), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x - 1, currentCellIndex.y - 1), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x - 1, currentCellIndex.y), pCell);
        GetNeighbour(new Vector2(currentCellIndex.x - 1, currentCellIndex.y + 1), pCell);
    }

    private void GetNeighbour(Vector2 pIndex, FlowVector pCurrentCell)
    {
        if (_cellsInGrid.TryGetValue(pIndex, out FlowVector neighbourCell))
            pCurrentCell.AddNeighbour(neighbourCell);
    }
```

In `GenerateIntegrationField()`, most of the work for the pathfinding is done. It starts off with the "target cell", of which the cost is 0. 
While there are cells in `_openCells`, it takes the first from the queue and calls `UpdateNeighbourData()` for each neighbour of that cell. Then, it takes the known cost of the cell and adds the distance between the selected cell and the neighbour cell (depending on the direction, vertical/horizontal or diagonal), that's either 1 or 1.4. 

I made the decision to still use the `Distance()` function, as it seemed cleaner than to make another bunch of if/else's to check what direction they are. 

```csharp
    private void GenerateIntegrationField()
    {
        while (_openCells.Count > 0)
        {
            FlowVector selectedCell = _openCells.Peek();
            _openCells.Dequeue();
            _visitedCells.Add(selectedCell);

            foreach (var neighbour in selectedCell.NeighbourCells)
            {
                if (IsUnpassable(neighbour) || IsVisited(neighbour))
                    continue;

                UpdateNeighbourData(selectedCell, neighbour);
                _openCells.Enqueue(neighbour);
            }
        }
    }
```

```csharp
    private void UpdateNeighbourData(FlowVector selectedCell, FlowVector neighbour)
    {
        neighbour.Visited = true;
        float relativeDistanceToNeighbour = Vector3.Distance(selectedCell.Position, neighbour.Position);
        float newNeighbourDistance = selectedCell.Cost + relativeDistanceToNeighbour;
        if (newNeighbourDistance < neighbour.Cost)
        {
            neighbour.Cost = newNeighbourDistance;
            neighbour.PreviousCell = selectedCell;
        }

        neighbour.AssignHeatIntensity();
    }
```