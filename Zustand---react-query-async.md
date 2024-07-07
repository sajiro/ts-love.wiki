
`
import { create } from 'zustand'

const useCustomer = create((set) => ({
  id: 0,
setCustomer: (id) => { 
  set({id})
},
setData: ({name}) => { 
  set({name})
}
  //setCustomer: () => set((state) => ({ bears: state.bears + 1 })),
  //removeAllBears: () => set({ bears: 0 }),
}))


const MyComponent = (id:number) => {
 const {id, setData}  = useQuery(  
    ["customer", id], 
    ()=> fetch(`/%{id}.json`),
    {
        onSuccess: setData
    }
)
}`