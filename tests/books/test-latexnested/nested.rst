Nested directives
=================

.. prf:theorem:: A theorem with a nested lemma
   :label: thm-outer

   .. prf:lemma:: A lemma inside a theorem
      :label: lem-inner

      Text inside lemma.

.. prf:theorem:: A theorem with an unnumbered definition
   :label: thm-outer-unnum

   .. prf:definition:: An unnumbered definition
      :label: def-inner
      :nonumber:

      Text inside definition.

.. prf:remark:: An unnumbered remark
   :label: rem-outer
   :nonumber:

   .. prf:corollary:: A corollary inside a remark
      :label: cor-inner

      Text inside corollary.

.. prf:theorem:: Outer theorem
   :label: thm-proof

   .. prf:proof::

      Inner proof.

.. prf:theorem:: A theorem with a note
   :label: thm-note

   .. note::

      Text inside note.

.. prf:theorem::
   :label: thm-untitled

   .. prf:lemma::
      :label: lem-untitled

      Text inside untitled lemma.
