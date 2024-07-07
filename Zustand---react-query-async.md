###
```// src/store.ts
import { create } from 'zustand';

interface CustomerState {
  id: number;
  name?: string;
  setCustomer: (id: number) => void;
  setData: (data: { name: string }) => void;
}

export const useCustomer = create<CustomerState>((set) => ({
  id: 0,
  setCustomer: (id) => set({ id }),
  setData: (data) => set({ name: data.name }),
}));
```