# Command Step Initiated

This event is appended to the [[event stream]] backing the [[command]] instance when a new step has been initiated.  The process (or processes) that perform this command step can be triggered by the [[notification]] of that event and should write back a [[command step completed|Command Step Completed Event]] event when the work is completed.