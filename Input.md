```
import React from 'react';
import { loader } from 'graphql.macro';
import { Input } from 'react-apollo-forms';

export default function() {
  const mutation = loader('./mutation.gql');

  return (
    <Input
      mutation={mutation}
      value="Barry Allen"
      valuePath="name"
    />
  );
}