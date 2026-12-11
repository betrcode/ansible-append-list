# How to append to a list in Ansible

In this repository you can find examples of how to append things to lists in Ansible.

The original blog post can be found at:
[https://blog.crisp.se/2016/10/20/maxwenzin/how-to-append-to-lists-in-ansible](https://blog.crisp.se/2016/10/20/maxwenzin/how-to-append-to-lists-in-ansible)

The examples make use of the builtin [set_fact module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/set_fact_module.html).

## Methods demonstrated

### Using the `+` operator (original examples)

The `+` operator concatenates two lists. Wrap a single item in brackets to append it:

```yaml
# Merge two lists
merged: "{{ list_one + list_two }}"

# Append a single item
my_list: "{{ my_list + [new_item] }}"
```

Works with all types: strings, integers, booleans, maps, and nested lists.

### Using the `union` filter

The [`union` filter](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/union_filter.html) merges two lists and **removes duplicates**:

```yaml
result: "{{ list_one | union(list_two) }}"
```

Use this when you need to combine lists but avoid duplicate entries.

### Using the `flatten` filter

The [`flatten` filter](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/flatten_filter.html) takes a list of lists and flattens it into a single list:

```yaml
result: "{{ [existing_list, [new_item]] | flatten }}"
```

Useful when building a list from multiple sources or when you have nested lists.

### Using `set_fact` in a loop

You can build a list iteratively by looping over items:

```yaml
- set_fact:
    collected: "{{ collected + [item] }}"
  loop:
    - apple
    - banana
    - cherry
```

Useful when you need to conditionally append items using `when` on each iteration.

### Using the `default([])` filter for safe initialization

Append to a list without needing to initialize it first:

```yaml
my_list: "{{ my_list | default([]) + [new_item] }}"
```

This avoids errors when the variable hasn't been defined yet.

## How to run demonstration
`ansible-playbook demo-append-list.yml`

or (if the file is made executable)

`./demo-append-list.yml`

## Example output
```shell
$ ansible-playbook demo-append-list.yml
 [WARNING]: provided hosts list is empty, only localhost is available. Note that the implicit localhost does not match 'all'

PLAY [localhost] ***************************************************************

TASK [Gathering Facts] *********************************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "msg": "Append list to list, or merge two lists"
}

TASK [Setup two lists to be merged] ********************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "list_one": [
        1,
        2,
        3
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "list_two": [
        4,
        5,
        6
    ]
}

TASK [Merge the two lists] *****************************************************
ok: [localhost]

TASK [Demonstrate merged lists] ************************************************
ok: [localhost] => {
    "lists_merged": [
        1,
        2,
        3,
        4,
        5,
        6
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "msg": "Append/merge list of maps to list"
}

TASK [Setup two lists to be merged] ********************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "list_one": [
        {
            "first_name": "John",
            "last_name": "Doe"
        },
        {
            "first_name": "Jane",
            "last_name": "Doe"
        }
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "list_two": [
        {
            "first_name": "Douglas",
            "last_name": "Adams"
        },
        {
            "first_name": "Frederic",
            "last_name": "Bastiat"
        }
    ]
}

TASK [Merge the two lists of maps] *********************************************
ok: [localhost]

TASK [Demonstrate merged lists] ************************************************
ok: [localhost] => {
    "lists_merged": "[{'first_name': 'John', 'last_name': 'Doe'}, {'first_name': 'Jane', 'last_name': 'Doe'}] + [{'first_name': 'Douglas', 'last_name': 'Adams'}, {'first_name': 'Frederic', 'last_name': 'Bastiat'}]"
}

TASK [Initialize an empty list] ************************************************
ok: [localhost]

TASK [Setup a integer variable] ************************************************
ok: [localhost]

TASK [Append item to list] *****************************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "the_list": [
        5
    ]
}

TASK [Append another item to the list] *****************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "the_list": [
        5,
        6
    ]
}

TASK [Initialize an empty list for our truths] *********************************
ok: [localhost]

TASK [Setup a boolean variable] ************************************************
ok: [localhost]

TASK [Append boolean to list] **************************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "my_thruths": [
        true
    ]
}

TASK [Append another boolean to the list] **************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "my_thruths": [
        true,
        false
    ]
}

TASK [Initialize an empty list for our strings] ********************************
ok: [localhost]

TASK [Setup a string variable] *************************************************
ok: [localhost]

TASK [Append string to list] ***************************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "my_strings": [
        "Max"
    ]
}

TASK [Append another item to the list] *****************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "my_strings": [
        "Max",
        "Power"
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "msg": "Append to list using the union filter (deduplicates)"
}

TASK [Setup two lists with overlapping values] *********************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "list_one": [
        1,
        2,
        3
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "list_two": [
        3,
        4,
        5
    ]
}

TASK [Merge lists with union (removes duplicates)] *****************************
ok: [localhost]

TASK [Demonstrate union result (no duplicate 3)] *******************************
ok: [localhost] => {
    "lists_union": [
        1,
        2,
        3,
        4,
        5
    ]
}

TASK [Append a single item with union] *****************************************
ok: [localhost]

TASK [Demonstrate appending single item with union] ****************************
ok: [localhost] => {
    "lists_union": [
        1,
        2,
        3,
        4,
        5,
        6
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "msg": "Append to list using the flatten filter"
}

TASK [Setup a list and items to append] ****************************************
ok: [localhost]

TASK [debug] *******************************************************************
ok: [localhost] => {
    "my_list": [
        1,
        2,
        3
    ]
}

TASK [Append using flatten to merge nested lists] ******************************
ok: [localhost]

TASK [Demonstrate flattened result] ********************************************
ok: [localhost] => {
    "my_list": [
        1,
        2,
        3,
        4,
        5
    ]
}

TASK [Append a single item using flatten] **************************************
ok: [localhost]

TASK [Demonstrate appending single item with flatten] **************************
ok: [localhost] => {
    "my_list": [
        1,
        2,
        3,
        4,
        5,
        6
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "msg": "Append to list in a loop using set_fact"
}

TASK [Initialize an empty list] ************************************************
ok: [localhost]

TASK [Append items in a loop] **************************************************
ok: [localhost] => (item=apple)
ok: [localhost] => (item=banana)
ok: [localhost] => (item=cherry)

TASK [Demonstrate list built from loop] ****************************************
ok: [localhost] => {
    "collected": [
        "apple",
        "banana",
        "cherry"
    ]
}

TASK [Append items from a variable list using loop] ****************************
ok: [localhost] => (item=date)
ok: [localhost] => (item=elderberry)

TASK [Demonstrate list after second loop] **************************************
ok: [localhost] => {
    "collected": [
        "apple",
        "banana",
        "cherry",
        "date",
        "elderberry"
    ]
}

TASK [debug] *******************************************************************
ok: [localhost] => {
    "msg": "Append to list using default([]) for safe initialization"
}

TASK [Append to a list that may not exist yet (safe pattern)] ******************
ok: [localhost]

TASK [Demonstrate list created from undefined variable] ************************
ok: [localhost] => {
    "safe_list": [
        "first"
    ]
}

TASK [Append another item using the same safe pattern] *************************
ok: [localhost]

TASK [Demonstrate list after second append] ************************************
ok: [localhost] => {
    "safe_list": [
        "first",
        "second"
    ]
}

PLAY RECAP *********************************************************************
localhost                  : ok=57   changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

## Ansible version

Demo built with Ansible version 2.6.5
Tested up to version 2.15.13
