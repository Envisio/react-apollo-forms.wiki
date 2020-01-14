```
import React from 'react';
import { Button } from 'react-apollo-forms';
import { loader } from 'graphql.macro';

export default function() {
  const mutation = loader('./mutation.gql');

  return (
    <Button
      mutation={mutation}
    >
      Click
    </Button>
  );
}
```
