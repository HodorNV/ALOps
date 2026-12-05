```yaml
    - task: ALOpsTranslationCheck@3
      displayName: 'ALOps Translation Check'
      inputs:
        source_path:                          # Folder searched recursively for *.g.xlf files (AL writes them to <project>/Translations). Leave empty to search the workspace. .alpackages and .git folders are skipped. $(source_path) $(source_path) $(source_path)
        languages:                            # Comma-separated target languages to check, e.g. nl-NL,de-DE. Leave empty to check every language file next to the *.g.xlf. A listed language without a file counts every unit as missing. $(languages) $(languages) $(languages)
        fail_on: none                         # When the task fails. none: report everything as warnings. missing: fail on missing translations. stale: fail on missing or stale translations. any: also fail on orphaned trans-units. Findings below the chosen level are still reported as warnings. $(fail_on) $(fail_on) $(fail_on)
        ignore:                               # Trans-units to skip, one wildcard pattern per line (or separated by ;). A pattern matches the trans-unit ID (e.g. 'Table 2328808854 - Field *') or the Xliff Generator note (e.g. 'Codeunit MyCodeunit - NamedType *'). $(ignore) $(ignore) $(ignore)
        max_items: 10                         # How many findings per language and category are listed in the log and the Markdown report. The JSON report always lists every finding. 0 lists none. $(max_items) $(max_items) $(max_items)
        report_path:                          # Folder for ALOpsTranslationReport.json and ALOpsTranslationReport.md. Leave empty to use the agent's temp folder. $(report_path) $(report_path) $(report_path)
        publish_report: false                 # Publish the report files as the ALOpsTranslationReport build artifact. $(publish_report) $(publish_report) $(publish_report)
```

