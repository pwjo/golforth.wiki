Fold so ca?:
=============
`
\ basic working folds, only for binary block
\ : golf_foldr { arr xt -- varies }
\     arr golf_sim
\     arr golf_array_len 1 u+do
\         xt execute
\     loop ;

\ : golf_foldl { arr xt -- varies }
\     arr 0 golf_array_nth
\     arr golf_array_len 1 u+do
\         arr i golf_array_nth
\         xt execute
\     loop ;
`