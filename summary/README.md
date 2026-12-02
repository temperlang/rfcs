# RFC Summary Meeting agendas

Files here are named with dates and facilitate going over the open RFCs and assigning action items.

Copy the most recent one, run a script like the below to find missing RFCs, check the Completeness of at least high priority items, and then go over each item with the team to fill in blanks, update status, and review and assign action items.

Running this from the parent directory will check for missing RFCs by comparing the contents of the rfcs directory to the link targets specified in a summary file.  Replace 2-Dec-2026 with yours.

```sh
diff <(ls rfcs/ | grep -v README.md | sort | perl -pe 's/\/$//') <(perl -ne 'print "$2\n" if m/^\[(\d+)]: \.\.\/rfcs\/(.*?)(?:\/(?:README.md)?)?$/' summary/2-Dec-2026.md | sort)
```
