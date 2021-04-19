- [Build History](https://github.com/JacobDomagala/TestAction/wiki/Build-Stats#build-history)
- [Past Builds](https://github.com/JacobDomagala/TestAction/wiki/Build-Stats#past-builds)
- [Templates that took longest to instantiate](https://github.com/JacobDomagala/TestAction/wiki/Build-Stats#templates-that-took-longest-to-instantiate)
- [Template sets that took longest to instantiate](https://github.com/JacobDomagala/TestAction/wiki/Build-Stats#template-sets-that-took-longest-to-instantiate)
- [Most expensive headers](https://github.com/JacobDomagala/TestAction/wiki/Build-Stats#Most-expensive-headers)
- [ClangBuildAnalyzer full report](build_stats/build_result.txt)
***
# Build History
**NOTE. The following builds were run on GitHub Action runners that use [2-core CPU and 7 GB RAM](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources)** <br><br> 
Configuration:
- Compiler: **Clang-10**
- Linux: **Ubuntu 20.04**
- Build Type: **Release**
- Unity Build: **OFF**
- Production Mode: **OFF**
<br><br>[![](https://github.com/JacobDomagala/TestAction/wiki/build_stats/graph.png)](https://github.com/JacobDomagala/TestAction/wiki/build_stats/graph.png)
## Past Builds
<details> <summary> <b> CLICK HERE TO SEE PAST BUILDS </b> </summary><table style="width:100%"><tr><th>Run</th><th>Date</th><th>Total time</th><th>vt-lib time</th><th>Tests and Examples</th><th>Commit SHA</th></tr><tr><td><b>6</b></td><td>19 April 2021</td><td>45min 20sec</td><td>8min 44sec</td><td>36min 36sec</td><td><a href='https://github.com/JacobDomagala/TestAction/commit/07fa6df64401dce992824e4bec2861783e161eb5'>Commit</a></td></tr><tr><td><b>5</b></td><td>19 April 2021</td><td>49min 23sec</td><td>9min 27sec</td><td>39min 56sec</td><td><a href='https://github.com/JacobDomagala/TestAction/commit/3006579a7fc27275c65eca4fae033b4b9743c4a7'>Commit</a></td></tr><tr><td><b>4</b></td><td>17 April 2021</td><td>45min 33sec</td><td>8min 46sec</td><td>36min 47sec</td><td><a href='https://github.com/JacobDomagala/TestAction/commit/69009bde4fab75dfc200965267f31c95524a11ca'>Commit</a></td></tr><tr><td><b>3</b></td><td>17 April 2021</td><td>53min 32sec</td><td>10min 20sec</td><td>43min 12sec</td><td><a href='https://github.com/JacobDomagala/TestAction/commit/a9ab0f8d6923d2e7a90653913b3f42680c7b73e7'>Commit</a></td></tr></table></details>
 
*** 
# Build Stats
Following graphs were generated using data created by [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer) 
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
| **9** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<vt::runtime::component::detail::DiagnosticBase, checkpoint::UnpackerBuffer<checkpoint::buffer::UserBuffer>, checkpoint::UnpackerBuffer<checkpoint::buffer::IOBuffer>, checkpoint::Sizer>::_recur_register` | **358** | **78** |
| **10** | ` fmt::v7::detail::write<char, std::back_insert_iterator<std::__cxx11::basic_string<char> >, long double, 0>` | **786** | **34** |
| **11** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::MsgSharedPtr` | **311** | **87** |
| **12** | ` vt::messaging::MsgSharedPtr<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >::init` | **306** | **88** |
| **13** | ` vt::messageRef<vt::messaging::ActiveMsg<vt::messaging::ActiveEnvelope> >` | **306** | **88** |
*** 
## Template sets that took longest to instantiate 
[![](https://github.com/JacobDomagala/TestAction/wiki/build_stats/most_expensive_templates_sets.png)](https://github.com/JacobDomagala/TestAction/wiki/build_stats/most_expensive_templates_sets.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | ` std::unordered_map<$>` | **22623** | **12** |
| **1** | ` std::_Hashtable<$>` | **23713** | **10** |
| **2** | ` std::unique_ptr<$>` | **16118** | **10** |
| **3** | ` std::__uniq_ptr_impl<$>` | **16118** | **9** |
| **4** | ` std::__detail::_Hashtable_alloc<$>` | **23713** | **6** |
| **5** | ` std::tuple<$>` | **29101** | **4** |
| **6** | ` std::pair<$>` | **29451** | **4** |
| **7** | ` checkpoint::dispatch::Traverse::with<$>` | **4981** | **22** |
| **8** | ` checkpoint::instantiateObjSerializer<$>` | **614** | **180** |
| **9** | ` checkpoint::dispatch::vrt::InstantiateTupleHelper<$>::_recur_register` | **614** | **180** |
| **10** | ` checkpoint::dispatch::vrt::instantiateObjSerializerImpl<$>` | **4298** | **25** |
| **11** | ` std::__detail::_Hash_node<$>` | **22631** | **4** |
| **12** | ` std::__detail::_Hash_node_value_base<$>` | **22630** | **4** |
| **13** | ` __gnu_cxx::__aligned_buffer<$>` | **22638** | **4** |
*** 
## Most expensive headers 
[![](https://github.com/JacobDomagala/TestAction/wiki/build_stats/most_expensive_headers.png)](https://github.com/JacobDomagala/TestAction/wiki/build_stats/most_expensive_headers.png)
| Label | Name | Times | Avg (ms) |
|---|:---:|---|---|
| **0** | `src/vt/transport.h` | **229** | **3558** |
| **1** | `tests/unit/test_harness.h` | **200** | **2769** |
| **2** | `src/vt/vrt/collection/collection_headers.h` | **230** | **1166** |
| **3** | `src/vt/vrt/collection/manager.h` | **285** | **900** |
| **4** | `tests/unit/test_parallel_harness.h` | **182** | **1227** |
| **5** | `src/vt/config.h` | **392** | **528** |
| **6** | `src/vt/pool/pool.h` | **339** | **530** |
| **7** | `src/vt/collective/collective_alg.h` | **274** | **652** |
| **8** | `src/vt/messaging/active.h` | **315** | **535** |
| **9** | `src/vt/runtime/component/component_pack.h` | **356** | **424** |
| **10** | `src/vt/pipe/callback/cb_union/cb_raw_base.h` | **282** | **535** |
| **11** | `src/vt/collective/reduce/operators/default_msg.h` | **274** | **543** |
| **12** | `lib/fmt/fmt/format.h` | **786** | **186** |
| **13** | `src/vt/pipe/callback/handler_send/callback_send_tl.h` | **280** | **519** |
| **14** | `tests/extern/googletest/googletest/include/gtest/gtest.h` | **206** | **646** |
| **15** | `src/vt/runtime/component/diagnostic.h` | **358** | **304** |
| **16** | `src/vt/sequence/sequencer_headers.h` | **235** | **458** |
| **17** | `checkpoint/install/include/checkpoint/checkpoint.h` | **359** | **229** |
| **18** | `src/vt/vrt/context/context_vrtmanager.h` | **236** | **335** |
| **19** | `src/vt/rdmahandle/manager.h` | **253** | **263** |
*** 
