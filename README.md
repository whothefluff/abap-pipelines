# abap-pipelines

Processes in ABAP that read like their own description: small steps in a row, with an optional transaction around them.

## Why

The usual ABAP process is one long method: a call, `if error eq abap_true`, `return`, the next call, and so on.
Somewhere in the middle there is a `commit work`, and nobody dares to touch it.

Here:

- **One step, one class.**
  Each one has a single `run( )` and knows nothing about the others.
- **Error handling in one place.**
  One default for all steps, with another one for the steps that need it.
- **No work after an error.**
  The first step with an exception ends the pipeline, without a single `if`.
- **An early end without an error.**
  A step calls `i_context->continue( abap_false )`, and the skip handling replaces the rest.
- **The compiler knows the RAP phases.**
  After `continue( )` the builder only offers the save phase, so a step can't end up in the wrong one.
- **No hidden commit.**
  The pipeline returns a finalizer, and only its `complete( )` commits.

## Examples

### A step

```abap
class label_printing definition ##CLASS_FINAL
                     create public.

  public section.

    interfaces: zif_pl_step_execution.

endclass.
class label_printing implementation.

  method zif_pl_step_execution~run.

    final(goods_receipt) = cast goods_receipt_context( i_context ).

    goods_receipt->printer( )->print( goods_receipt->labels( ) ).

  endmethod.

endclass.
```

The context is a class of yours: it implements `zif_pl_step_context` and carries the data from step to step.

### A pipeline with a transaction

```abap
final(builder) = new zcl_txnl_pl_builder_fty( )->from( i_def_error_handling = new error_collection( )
                                                       i_def_skip_handling = new silent_skip( ) ).

final(interaction_phase) = builder->add_to_interaction_phase( new stock_update( ) )->add_to_interaction_phase( new invoice_proposal( ) ).

final(goods_receipt) = interaction_phase->continue( )->add_to_save_phase( new label_printing( ) )->build( ).
```

And its use:

```abap
final(context) = cast zif_pl_step_context( new goods_receipt_context( delivery ) ).

final(transaction) = goods_receipt->apply( context ).

if context->errors( )->is_empty( ).

  transaction->complete( ).

else.

  transaction->abort( ).

endif.
```

### A pipeline without transaction

A failed notification is no reason for an alarm, so that step has its own error handling.

```abap
final(import_builder) = new zcl_pl_step_builder_fty( )->from( i_def_error_handling = new alarm( )
                                                              i_def_skip_handling = new silent_skip( ) ).

import_builder->add( new file_download( ) )->add( new price_update( ) ).

final(nightly_import) = import_builder->add( i_execution = new team_notification( )
                                             i_error_handling_ovrrd = new shrug( ) )->build( ).

nightly_import->start( import_context ).
```

## Dependencies

Pull these with [abapGit](https://abapgit.org) first, in this order:

1. [abap-message-component](https://github.com/whothefluff/abap-message-component)
2. [abap-exceptions](https://github.com/whothefluff/abap-exceptions)
3. [abap-messages](https://github.com/whothefluff/abap-messages)

Works in ABAP Cloud, also on steampunk (SAP BTP ABAP environment).
All public classes have a C1 release, so ABAP Cloud code in other software components can use them.
