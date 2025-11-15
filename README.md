# Show-Tree

A simple PowerShell function that prints a directory structure in a
readable tree format.\
Useful for documenting small projects or quickly reviewing folder
layouts.\
The output is printed to the console and saved to `directory_tree.txt`.

## Features

-   Recursive directory traversal
-   Optional file display
-   Exclusion list for folders and files
-   Text-based tree formatting (`├──`, `└──`, etc.)
-   Quietly skips inaccessible directories

## Usage

``` powershell
"" | Out-File "directory_tree.txt"
Show-Tree -Path "." -Exclude @('__pycache__', '.venv', 'node_modules') -ShowFiles:$true
```

## Function

``` powershell
function Show-Tree {
    param(
        [string]$Path = ".",
        [string]$Indent = "",
        [switch]$IsLast = $true,
        [string[]]$Exclude = @('__pycache__', '.venv'),
        [switch]$ShowFiles = $true
    )

    $item = Get-Item $Path -ErrorAction SilentlyContinue
    if (-not $item) { return }

    $name = $item.Name
    if ($name -in $Exclude) { return }

    if ($Indent -eq "") {
        Write-Output $name | Tee-Object -FilePath "directory_tree.txt" -Append
    } else {
        $branch = if ($IsLast) { "└── " } else { "├── " }
        Write-Output ($Indent + $branch + $name) | Tee-Object -FilePath "directory_tree.txt" -Append
    }

    if ($item.PSIsContainer) {
        try {
            $children = Get-ChildItem $Path -ErrorAction Stop |
                Where-Object {
                    if ($_.PSIsContainer) { $_.Name -notin $Exclude }
                    elseif ($ShowFiles) { $true }
                }
            $count = $children.Count

            for ($i = 0; $i -lt $count; $i++) {
                $child = $children[$i]
                $newIndent = $Indent + ($IsLast ? "    " : "│   ")
                $isLastChild = ($i -eq $count - 1)
                Show-Tree -Path $child.FullName -Indent $newIndent -IsLast $isLastChild -Exclude $Exclude -ShowFiles:$ShowFiles
            }
        } catch { }
    }
}
```

## Example Output

    project
    ├── src
    │   ├── main.py
    │   └── utils.py
    └── tests
        └── test_main.py
