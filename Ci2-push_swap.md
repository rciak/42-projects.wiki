# Learnings and notes - short

# j

1. Writing generic code in `C` using void pointers has not only the obvious
  and important advantage of avoiding (almost) duplicated code, but also quite
  some disandvantages that I was not so much aware of, e.g.

    * Codes get ugly in other locations due to the need to cast pointers:
      Instead of writing something like
      `node->obj->group.starts` one need to write the lengthy and ugly
      `((t_ps_obj *)node->obj)->goal.starts`. Without generic code
      (when skiping the intermediate struct `t_obj`) one could
      even write only
      `node->group.starts`
  
1. b
2. 

# Learnings and notes - more detailed

1.
    *

    *

      ```math
      e^{2\pi i} = 1
      ```

2. No additional details

# Collection of open questions
