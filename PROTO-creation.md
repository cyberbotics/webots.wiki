This page documents the rules to take care when creating a new PROTO file.

## Guidelines

https://www.cyberbotics.com/doc/reference/proto-design-guidelines?version=develop

## Parameter comments

- If a field is connected directly to the root node with an IS => e.g. "# Is `RootNodeType.fieldname`."
- If the field is a slot, use the following formula => "# Extends the robot with new nodes in the XXX slot.""
- Other cases => Start with a conjugated verb (In most cases: "Defines") and end with a '.': "# Defines ... ."
    - boolean = > "# Defines whether ... ."