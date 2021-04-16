# Build History
[![](https://github.com/JacobDomagala/TestAction/wiki/build_stats/build_status_badge.svg)](https://github.com/JacobDomagala/TestAction/wiki/build_stats/build_status_badge.svg)
[![](https://github.com/JacobDomagala/TestAction/wiki/build_stats/graph.png)](https://github.com/JacobDomagala/TestAction/wiki/build_stats/graph.png)
<details> <summary> See past builds </summary>
<table style="width:100%"><tr><th>Run</th><th>Total</th><th>vt-lib</th><th>Tests and Examples</th><th>Merge Commit</th></tr><tr><td height="50"><b>0</b></td><td>50</td><td><b>35</b></td><td>25</td></tr>

</table>
</details>

*** 
# Build stats
## Templates that took longest to instantiate 
[![](https://github.com/JacobDomagala/TestAction/wiki/build_stats/most_expensive_templates.png)](https://github.com/JacobDomagala/TestAction/wiki/build_stats/most_expensive_templates.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` checkpoint::instantiateObjSerializer<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>` | **358** | **252** |
| **1** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::Footprinter, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **358** | **252** |
| **2** | ` fmt::v7::detail::vformat_to<char>` | **393** | **221** |
| **3** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::ManagedBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **358** | **180** |
| **4** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **358** | **142** |
| **5** | ` fmt::v7::detail::format_handler<fmt::v7::detail::buffer_appender<char>, char, fmt::v7::basic_format_context<fmt::v7::detail::buffer_appender<char>, char> >::on_format_specs` | **393** | **127** |
| **6** | ` vt::location::EntityLocationCoord<int>::EntityLocationCoord` | **488** | **100** |
| **7** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::PackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **358** | **115** |
| **8** | ` std::make_unique<vt::location::EntityLocationCoord<int>>` | **244** | **166** |
*** 


